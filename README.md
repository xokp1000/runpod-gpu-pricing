# RunPod Pricing: What Each GPU Actually Costs Per Hour, What Storage and Serverless Add to the Bill, and When to Look Elsewhere

RunPod is a GPU cloud that rents H100s, RTX 4090s, B300s and 30+ other cards by the second, with no contract and no monthly minimum. As of the pricing page dated December 3, 2026, on-demand Pods run from **$0.16/hr** (RTX A5000, Community Cloud) to **$9.29/hr** (B300, Secure Cloud), with no fees for data in or out. The catch is that the price you pay depends on which of RunPod's two "clouds" you deploy into, and a few billing rules around storage can quietly add real money to a month.

This piece walks through the full price list, the storage tiers that catch most people out, how Serverless compares to always-on Pods, and the account limits worth knowing before you deposit anything.

## Quick pick

Most people testing things out should start on **Community Cloud**: an RTX 4090 there is **$0.34/hr**, versus $0.89/hr on Secure Cloud. For anything production-facing or with sensitive data, Secure Cloud is what RunPod's own documentation points to. 👉 [See the full price list on RunPod's pricing page](https://runpod.io/pricing?ref=9vs4cwnv)

Prices move sometimes weekly (RunPod cut the B300 from $10.49 to $9.29/hr on December 4, 2026, and nothing else on the page changed that day), so treat everything below as a snapshot and confirm on the console before you deploy.

## The full picture: Pods, Serverless, Clusters, Storage

RunPod's "plans" aren't tiers, they're product lines. Here's what each one costs and how it bills, all confirmed against the official pricing page and docs in December 2026.

| Product line | What it is | Price range | Billing cycle | Entry |
| --- | --- | --- | --- | --- |
| **Pods, Community Cloud** | On-demand GPU container on peer hosts | $0.16–$5.98/hr by GPU | Per second | [Browse Community Pod prices](https://runpod.io/pricing?ref=9vs4cwnv) |
| **Pods, Secure Cloud** | Same Pods in T3/T4 data centers | $0.27–$9.29/hr by GPU | Per second | Same page, pick Secure |
| **Serverless** | Workers that spin up per request, scale to zero | $0.58–$13.99/hr by GPU class | Per second, only while serving | [Compare Serverless rates](https://runpod.io/pricing?ref=9vs4cwnv) |
| **Clusters** | Multi-GPU machines for distributed training | $2.15–$10.79/hr per GPU (on-demand) | Per second; reserved terms via sales | Sales contact |
| **Storage** | Container disk, volume disk, network volume | $0.05–$0.20/GB/mo | Per second (network volumes hourly) | Included at deploy |

### Pod prices per hour, both clouds

| GPU | VRAM | Community | Secure |
| --- | --- | --- | --- |
| RTX A5000 | 24 GB | $0.16 | $0.27 |
| RTX 4090 | 24 GB | $0.34 | $0.89 |
| RTX 5090 | 32 GB | $0.69 | $1.39 |
| RTX A6000 | 48 GB | $0.33 | $0.69 |
| L40S | 48 GB | $0.79 | $1.09 |
| A100 SXM | 80 GB | $1.39 | $2.19 |
| RTX Pro 6000 | 96 GB | $1.69 | $2.69 |
| H100 SXM | 80 GB | $2.69 | $4.39 |
| H200 | 141 GB | $3.59 | $5.29 |
| B200 | 180 GB | $5.98 | $8.99 |

Secure Cloud also carries cards the Community list doesn't highlight: H100 PCIe at $2.89/hr, H100 NVL at $3.19/hr, A100 PCIe at $2.09/hr, A40 at $0.59/hr, RTX 3090 at $0.50/hr, and the B300 at $9.29/hr with 288 GB of HBM3e, 251 GB RAM and 32 vCPUs.

One pairing worth noticing: an H100 SXM on Community Cloud and an RTX Pro 6000 on Secure Cloud both cost **$2.69/hr**. If your model fits in 96 GB on a single card and you care about reliability, the Pro 6000 on Secure is the better trade.

### Serverless worker rates

Serverless bills per second while a worker is serving a request and nothing when it isn't. Current per-hour rates: B300 $13.99, B200 $12.19, H200 $6.99, H100 $5.89, RTX Pro 6000 class $3.69, A100 $2.99, RTX 5090 $1.89, L40/L40S/6000 Ada class $1.89, RTX 4090 $1.34, and the 24 GB class (L4, A5000, 3090) $0.75, down to $0.58 for 16 GB cards. FlashBoot cold starts are claimed to run under 200 ms, and a worker's idle timeout defaults to 5 seconds, which bills as part of the request.

### Cluster rates

On-demand clusters (per GPU, per hour): B300 $10.79, B200 $9.59, H200 SXM $6.35, H100 SXM $4.79, A100 SXM $2.15. Reserved clusters run on 1–12+ month terms and are not published; you get pricing through sales.

### Storage: the part people forget

| Storage type | Rate |
| --- | --- |
| Container disk (running) | $0.10/GB/mo |
| Volume disk, running | $0.10/GB/mo |
| Volume disk, **stopped** | **$0.20/GB/mo** |
| Network volume, under 1 TB | $0.07/GB/mo |
| Network volume, over 1 TB | $0.05/GB/mo |
| Network volume, high performance | $0.14/GB/mo |

## A stopped Pod is not a free Pod

This is the single most common billing surprise. When you stop a Pod, the GPU stops charging, and the container disk is both uncharged and erased. But a volume disk attached to a stopped Pod bills at **double the running rate**, $0.20/GB/month. A 200 GB volume left on a stopped Pod for a month costs $40. A 100 GB idle volume costs $20/month, which is roughly the price of running an H100 SXM for four-plus hours.

The fix is cheap: keep model weights and datasets on a network volume ($0.07/GB/mo under 1 TB, portable between Pods), not on a per-Pod volume, and delete volumes you're done with. For long-term archival, RunPod's own docs say to back up critical data outside RunPod entirely.

There's also a hard edge at zero balance. When your account hits $0, all Pods stop. Pods attached to a network volume stop with data preserved; Pods without one get terminated and the data is gone. Low-balance notifications and auto-pay both exist in the billing settings, and turning one of them on is a five-minute job that prevents the worst outcome here.

To put real numbers on a month: at 176 GPU-hours (8 hours × 22 weekdays), an RTX 4090 on Community runs $59.84, the same card on Secure runs $156.64, and an H100 SXM on Secure runs $772.64. A 24/7 H100 SXM never stopped works out to roughly $3,160/month. A forgotten running H100 burns about $69 a day.

## Community vs Secure: what the 31–43% discount actually buys

Community Cloud is 31–43% cheaper than Secure on the data-center cards RunPod lists, and the gap is wider on consumer cards ($0.34 vs $0.89 for a 4090). You're renting from third-party peer hosts rather than RunPod's own T3/T4 facilities, and reliability is variable: community reviewers have reported Community machines dropping out mid-job.

The bigger issue for planning: RunPod's documentation says it has **stopped accepting new Community hosts**. Existing capacity stays online, but you shouldn't build a production plan around a supply side that isn't growing. For experiments and checkpointed training where a restart costs you minutes, Community is still the best value on the platform. For anything a customer depends on, pay the Secure premium.

## Pod or Serverless? The break-even rule

Serverless costs more per hour than an equivalent Pod but scales to zero when no requests arrive. The decision reduces to one ratio, Pod price ÷ Serverless price, which is the fraction of an always-on Pod's hours your workers can sit busy before Serverless becomes the expensive option:

- H100: $4.39 vs $5.89 ≈ **49%**. If your endpoint serves requests less than about half the hours in a week, Serverless wins.
- RTX 4090: $0.89 vs $1.34 ≈ **66%**.
- RTX Pro 6000 (96 GB): $2.69 vs $3.69 ≈ **73%**.

Spike-y inference traffic usually clears these bars easily. A batch job running all day usually doesn't. RunPod's own worked examples show what both modes cost in practice: LoRA fine-tuning a 7B model on a 4090 for 3 hours is $2.07; a 13B model on an A100 for 6 hours is $8.34; a 24-hour quantized full fine-tune of a 70B on an H100 SXM is $71.76; and 100,000 batch inference requests on L40S Serverless come to about $7.00.

## Limits to know before you deposit

- **No spot or preemptible instances.** On-demand resources stay dedicated to your Pod and can't be displaced mid-run, which is good for long training jobs. It also means there's no bid mechanism if you were hoping to gamble on interrupted cheap hours; that's a Vast.ai feature, not a RunPod one.
- **No free tier.** The pricing page has no trial credit. The referral program gives new users a random bonus credit after they sign up through a referral link and load $10, and $10 is genuinely enough to evaluate the platform. Credits are non-refundable once deposited.
- **Default spend limit: $80/hour across all resources.** Fine for one GPU, but multi-GPU H100 or B200 setups will hit it fast until your usage tier rises automatically with account history.
- **You need one hour of credit** for your chosen configuration before an on-demand Pod will start.
- **Savings plans are deprecated** and no longer sold; existing plans run until expiration.
- **Payment options** include cards via Stripe, crypto (with KYC), and business invoicing for deposits over $5,000.

## Who RunPod pricing doesn't work for

Teams that need guaranteed capacity in one fixed region: on-demand inventory shifts, and the cheapest published rate is worthless if the card is out of stock when you deploy. Always-on 24/7 services: a reserved instance or dedicated box usually beats a per-second H100 running $3,160/month. Buyers wanting a fully managed stack (databases, CDN, support tiers on one bill) should look at general-purpose clouds instead. And anyone set on spot pricing will need a marketplace-style provider like Vast.ai, whose interruptible instances it claims run 50%+ cheaper than on-demand, with the obvious trade that they can be interrupted.

For reference on the high end: Lambda's 8x H100 on-demand listed at $4.59/GPU-hr in late November, slightly under RunPod's Cluster H100 at $4.79, though Lambda doesn't offer consumer cards like the 4090 at all. Modal and Replicate solve different problems (Python-function serverless and hosted model APIs respectively, rather than raw GPU rental).

Third-party reputation is mixed rather than glowing: RunPod's Trustpilot sits at a 3.5 TrustScore from 393 reviews, with 60% five-star and 22% one-star. Praise concentrates on fast deployment, per-second billing and the API; complaints center on GPU unavailability, Pods failing to start, and slow support. None of the complaints dispute the pricing itself.

## Final call

- Short experiments, ComfyUI, learning: Community Cloud, RTX A5000 at $0.16/hr or RTX 3090 at $0.50/hr.
- Image work and 14B-class models: Community RTX 4090 at $0.34/hr.
- Production, customer-facing inference, sensitive data: Secure Cloud, and the RTX Pro 6000 at $2.69/hr if 96 GB on one card fits your model.
- Bursty API traffic: Serverless, so you pay nothing between requests.
- Serious training or 100B+ models: H200, B200, B300, or talk to sales about reserved clusters if you'll run near-continuously for months.

Before you click deploy, confirm two things: move long-term files to a network volume so a stopped Pod isn't billing you at $0.20/GB/month, and set a low-balance alert so hitting $0 doesn't terminate a Pod without a network volume. Prices change often enough that the console is the only source that matters at checkout. 👉 [Check current RunPod GPU prices and deploy](https://runpod.io/pricing?ref=9vs4cwnv)
