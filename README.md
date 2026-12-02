<div align="center">

# Open Calculation Formulas & Benchmarks

**Verified client-side mathematical formulas, quantization tables, lending IRR math, and customs fee schedules.**

[![VeriToolkit](https://img.shields.io/badge/Live_Tools-VeriToolkit.com-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://veritoolkit.com)
[![Tools](https://img.shields.io/badge/Utilities-1%2C550%2B_Browser_Tools-2563EB?style=for-the-badge)](https://veritoolkit.com/directory)
[![Privacy](https://img.shields.io/badge/Execution-100%25_Client--Side-16A34A?style=for-the-badge)](https://veritoolkit.com)
[![Tracking](https://img.shields.io/badge/Telemetry-Zero_Server_Uploads-64748B?style=for-the-badge)](https://veritoolkit.com)

[LLM GPU VRAM](#1-local-llm-gpu-vram--gqa-kv-cache-sizing) · [Flat Rate → APR](#2-flat-interest-rate-to-effective-apr-regulation-z-irr) · [US CBP Tariffs](#3-us-import-customs-landed-cost-fob-mpf--hmf) · [Open Tools Index](#4-additional-open-reference-tools)

</div>

---

## 1. Local LLM GPU VRAM & GQA KV-Cache Sizing

Running open-weight models locally fails most often from **long-context KV-cache growth** and batch concurrency rather than model weight size alone. Grouped-Query Attention (GQA) shares fewer KV heads than query heads to reduce dynamic context memory.

```text
Weights_GiB        = (Params_B × 10^9 × (bpw / 8)) / 1024^3
KV_Bytes_Per_Token = 2 × Layers × KV_Heads × Head_Dim × KV_Bytes_Per_Val
Total_VRAM_GiB     = Weights_GiB + (KV_Bytes_Per_Token × Context × Batch) / 1024^3 + Runtime_Overhead_GiB
```

| Quantization | Approx. Precision (`bpw`) | Quality Profile | Typical Use Case |
| :--- | :--- | :--- | :--- |
| **BF16 / FP16** | `16.0 bpw` | Baseline reference | Fine-tuning, LoRA, unquantized evals |
| **Q8_0 (GGUF)** | `8.50 bpw` | Virtually lossless | High-precision coding & reasoning |
| **Q4_K_M (GGUF)** | `4.85 bpw` | Minimal perplexity drop | Standard local / `vLLM` production serving |
| **Q3_K_M (GGUF)** | `3.90 bpw` | Noticeable drop on `<=8B` | Tight VRAM fit for `32B–70B` models |

> **KV-Cache Tip:** Switching KV cache from `FP16` (`2` bytes/val) to `FP8` (`1` byte/val) cuts dynamic context memory exactly in half.
>
> 🔗 **Interactive Calculator:** [LLM GPU VRAM & Quantization Calculator →](https://veritoolkit.com/tools/dev/llm-gpu-vram-quantization-calculator)

---

## 2. Flat Interest Rate to Effective APR (Regulation Z IRR)

Dealer and equipment quotes advertised as a **flat interest rate** charge interest on 100% of original principal across the entire term—making the true reducing-balance APR nearly double the quoted flat rate.

```text
Monthly_Payment = (P + P × r_flat × Years) / n
Net_Disbursed   = P − (P × Fee_% + Fixed_Fee)
Solve Monthly IRR (i):
  Net_Disbursed = sum_{t=1..n} [ Monthly_Payment / (1 + i)^t ]
Nominal_APR     = 12 × i
Effective_EAR   = (1 + i)^12 − 1
```

| Quoted Flat Rate (`p.a.`) | 12-Month APR | 36-Month APR | 60-Month APR |
| :--- | :--- | :--- | :--- |
| **4.0% Flat** | `7.31% APR` | `7.51% APR` | `7.42% APR` |
| **6.0% Flat** | `10.90% APR` | `11.13% APR` | `10.91% APR` |
| **8.0% Flat** | `14.45% APR` | `14.68% APR` | `14.28% APR` |
| **10.0% Flat** | `17.97% APR` | `18.16% APR` | `17.54% APR` |

*(Benchmarks shown with zero upfront origination fees.)*

> 🔗 **Interactive Solver:** [Flat Rate to APR Converter →](https://veritoolkit.com/tools/finance/flat-rate-to-apr-converter)

---

## 3. US Import Customs Landed Cost (FOB MPF + HMF)

Unlike CIF-assessed markets, US Customs and Border Protection (CBP) generally evaluates *ad valorem* duty, Merchandise Processing Fee (MPF), and Harbor Maintenance Fee (HMF) against the commercial **FOB transaction value**.

```text
FOB_Value            = Units × Unit_FOB
Customs_Duty         = FOB_Value × (MFN_% + Additional_Tariff_%)
Formal_MPF (FY 2027) = clamp(FOB_Value × 0.003464, $34.58, $670.86)
Ocean_HMF            = FOB_Value × 0.00125   # $0.00 for Air, Truck, or Rail
Landed_Cost_Per_Unit = (FOB_Value + Customs_Duty + MPF + HMF + Logistics) / Units
```

| CBP Fee / Entry Tier | Rate | Floor / Cap | Scope |
| :--- | :--- | :--- | :--- |
| **Formal MPF (FY 2027 Oct 2026+)** | `0.3464%` of FOB | `$34.58` min / `$670.86` max | Formal entries `> $2,500` |
| **Formal MPF (FY 2026)** | `0.3464%` of FOB | `$33.58` min / `$651.50` max | FY 2026 formal entries |
| **Harbor Maintenance Fee (HMF)** | `0.125%` of FOB | No min / No cap | Ocean vessel imports only |
| **Informal Entry MPF** | `$2.69 / $8.06 / $12.09` | Fixed tier | Entries `<= $2,500` |

> 🔗 **Interactive Calculator:** [US Import Tariff & CBP Landed Cost Calculator →](https://veritoolkit.com/tools/ecommerce/us-import-tariff-landed-cost-calculator)

---

## 4. Additional Open Reference Tools

| Tool / Hub | Focus Area | Live Link |
| :--- | :--- | :--- |
| **UK Stamp Duty (SDLT)** | Residential & additional-property bands | [Open Calculator →](https://veritoolkit.com/tools/finance/uk-stamp-duty-sdlt-calculator) |
| **Cloud Egress Cost Comparator** | AWS S3 / GCP / Azure vs. Cloudflare R2 & B2 | [Open Comparator →](https://veritoolkit.com/tools/dev/cloud-egress-bandwidth-cost-comparator) |
| **Net Present Value (NPV)** | Discounted cash flows, WACC & Profitability Index | [Open Calculator →](https://veritoolkit.com/tools/finance/npv-calculator) |
| **Reference Cheat Sheets** | Quick formulas across Finance, Dev, Crypto & Time | [Browse 11 Cheat Sheets →](https://veritoolkit.com/cheatsheets) |
| **17-Country Tax & Pay Hubs** | Localized statutory payroll, tax & VAT calculators | [Explore Country Hubs →](https://veritoolkit.com/countries) |
| **Full Browser Tools Index** | Complete searchable suite (`1,550+` tools) | [VeriToolkit Directory →](https://veritoolkit.com/directory) |

---

<div align="center">

<sub>Public formula documentation only — no application source code is stored here. Verified offline execution at <a href="https://veritoolkit.com">veritoolkit.com</a>.</sub>

</div>
