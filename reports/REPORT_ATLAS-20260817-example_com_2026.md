# Research Finding Report: ATLAS-20260817-example_com_2026

**Project Atlas — Autonomous Web Anomaly Laboratory**  
*Mission Finding Classification & Evidence Dossier*

---

## 1. Executive Summary

| Parameter | Value |
| :--- | :--- |
| **Finding ID** | `ATLAS-20260817-example_com_2026` |
| **Target URL** | [https://example.com](https://example.com) |
| **Canonical Domain** | `example.com` |
| **Investigation Timestamp** | `2026-08-17T19:08:01.488386+00:00` |
| **Anomaly Score** | **`0`** |
| **Confidence Score** | **`0.95`** |
| **Overall Evidence State** | **`[OBSERVED]`** |
| **Classification** | **Standard Web Surface** |

### Scientific Analysis
Target https://example.com analyzed with Anomaly Score 0 (Confidence: 0.95, Classification: Standard Web Surface). Observed 0 signals across a 8-year span with HIGH_CAPTURE_CONTINUITY continuity.

---

## 2. Detected Anomaly Signals & Evidence States

| Signal | Category | Evidence State | Confidence | Weight | Evidence Description |
| :--- | :--- | :---: | :---: | :---: | :--- |
| *No anomalies detected* | - | `[OBSERVED]` | 1.00 | 0 | Standard web profile |

---

## 3. Visual Evidence

![Target Screenshot](../evidence/screenshots/example_com_20260817_190714_screenshot.png)

---

## 4. Temporal Analysis & Continuity


- **First Recorded Snapshot**: `20181209190236` (`2018-12-09T19:02:36Z`)
- **Latest Recorded Snapshot**: `20260817190801` (`2026-08-17T19:08:01.488386+00:00`)
- **Calculated Span**: `8 years`
- **Total Historical Observations**: `650 captures`
- **Unique Years Observed**: `6 years` (66.7% coverage)
- **Longest Evidence Gap**: `2.0 years`
- **Continuity Classification**: `ContinuityLevel.HIGH_CAPTURE_CONTINUITY` (*moderate_span_continuous*)


---

## 5. Technical Metadata


- **Document Title**: Example Domain
- **HTML Generator / CMS**: ``
- **Outbound Links Count**: 1
- **External Scripts Count**: 0
- **Images Count**: 0
- **Document Type**: ``


---

## 6. Observational Limitations & Gaps

- No critical observational limitations flagged.

---

## 7. Permanent Cryptographic Evidence Artifacts

| Type | File Name | SHA-256 Digest | Size | Source |
| :--- | :--- | :--- | :--- | :--- |
| `screenshot` | `example_com_20260817_190714_screenshot.png` | `04b93c1a2c020127...` | 19,288 bytes | `live` |
| `html` | `example_com_20260817_190714_rendered.html` | `ff67a9d764d6a236...` | 559 bytes | `live` |
| `metadata` | `example_com_20260817_190714_metadata.json` | `4c89a790dfaeccd1...` | 541 bytes | `live` |
| `timeline` | `example_com_20260817_190714_timeline.json` | `12d6a90edc844186...` | 314,922 bytes | `aggregated_archives` |
| `json` | `example_com_20260817_190714_evidence.json` | `499b08d1078a9d21...` | 4,754 bytes | `pipeline_engine` |

---

## 8. Machine Summary (JSON)

```json
{
  "finding_id": "ATLAS-20260817-example_com_2026",
  "target_url": "https://example.com",
  "canonical_domain": "example.com",
  "timestamp": "2026-08-17T19:08:01.488386+00:00",
  "anomaly_score": 0,
  "confidence": 0.95,
  "classification": "Standard Web Surface",
  "evidence_state": "OBSERVED",
  "signals": [],
  "timeline_metrics": {
    "first_seen": "20181209190236",
    "last_seen": "20260817190801",
    "earliest_iso": "2018-12-09T19:02:36Z",
    "latest_iso": "2026-08-17T19:08:01.488386+00:00",
    "years_span": 8,
    "total_captures": 650,
    "unique_years_observed": 6,
    "observed_year_ratio": 0.667,
    "longest_evidence_gap_years": 2.0,
    "average_captures_per_year": 72.22,
    "continuity_level": "HIGH_CAPTURE_CONTINUITY",
    "continuity_claim": "moderate_span_continuous",
    "archive_sources": [
      "commoncrawl",
      "live"
    ],
    "has_documented_failures": false,
    "failure_intervals": []
  },
  "metadata": {
    "title": "Example Domain",
    "generator": "",
    "description": "",
    "links_count": 1,
    "scripts_count": 0,
    "images_count": 0,
    "doctype": "",
    "headers": {
      "Date": "Mon, 17 Aug 2026 19:07:16 GMT",
      "Content-Type": "text/html",
      "Transfer-Encoding": "chunked",
      "Connection": "keep-alive",
      "Server": "cloudflare",
      "last-modified": "Wed, 12 Aug 2026 20:17:18 GMT",
      "allow": "GET, HEAD",
      "Age": "8335",
      "cf-cache-status": "HIT",
      "Content-Encoding": "br",
      "CF-RAY": "a2caf5f29a42d7f3-BOM"
    }
  },
  "evidence_state_breakdown": {},
  "artifacts": [
    {
      "artifact_id": "art_ss_example_com_20260817_190714",
      "artifact_type": "screenshot",
      "relative_path": "evidence/screenshots/example_com_20260817_190714_screenshot.png",
      "file_name": "example_com_20260817_190714_screenshot.png",
      "sha256": "04b93c1a2c020127fd125f3ce179b53259c160b7b24917d3e88e8991c2f5f09f",
      "size_bytes": 19288,
      "created_at": "2026-08-17T19:07:16.110788+00:00",
      "source": "live",
      "collection_method": "direct",
      "metadata": {
        "url": "https://example.com",
        "viewport": {
          "width": 1280,
          "height": 800
        }
      }
    },
    {
      "artifact_id": "art_html_example_com_20260817_190714",
      "artifact_type": "html",
      "relative_path": "evidence/html/example_com_20260817_190714_rendered.html",
      "file_name": "example_com_20260817_190714_rendered.html",
      "sha256": "ff67a9d764d6a2367a187734e697f6a53217db9a21c101d410a113ca871a299d",
      "size_bytes": 559,
      "created_at": "2026-08-17T19:07:16.194351+00:00",
      "source": "live",
      "collection_method": "direct",
      "metadata": {
        "status_code": 200,
        "final_url": "https://example.com/"
      }
    },
    {
      "artifact_id": "art_meta_example_com_20260817_190714",
      "artifact_type": "metadata",
      "relative_path": "evidence/metadata/example_com_20260817_190714_metadata.json",
      "file_name": "example_com_20260817_190714_metadata.json",
      "sha256": "4c89a790dfaeccd165189d5730fddf9a52dec2b49e1819b577ea8e98b5c52a25",
      "size_bytes": 541,
      "created_at": "2026-08-17T19:07:16.323826+00:00",
      "source": "live",
      "collection_method": "direct",
      "metadata": {
        "fields_extracted": [
          "title",
          "generator",
          "description",
          "links_count",
          "scripts_count",
          "images_count",
          "doctype",
          "headers"
        ]
      }
    },
    {
      "artifact_id": "art_tl_example_com_20260817_190714",
      "artifact_type": "timeline",
      "relative_path": "evidence/timeline/example_com_20260817_190714_timeline.json",
      "file_name": "example_com_20260817_190714_timeline.json",
      "sha256": "12d6a90edc84418607289f2094a7b3d0e9c659e325bab53372fc5f96c14066b1",
      "size_bytes": 314922,
      "created_at": "2026-08-17T19:08:01.502734+00:00",
      "source": "aggregated_archives",
      "collection_method": "cdx_fusion",
      "metadata": {
        "first_seen": "20181209190236",
        "last_seen": "20260817190801",
        "earliest_iso": "2018-12-09T19:02:36Z",
        "latest_iso": "2026-08-17T19:08:01.488386+00:00",
        "years_span": 8,
        "total_captures": 650,
        "unique_years_observed": 6,
        "observed_year_ratio": 0.667,
        "longest_evidence_gap_years": 2.0,
        "average_captures_per_year": 72.22,
        "continuity_level": "HIGH_CAPTURE_CONTINUITY",
        "continuity_claim": "moderate_span_continuous",
        "archive_sources": [
          "commoncrawl",
          "live"
        ],
        "has_documented_failures": false,
        "failure_intervals": []
      }
    }
  ]
}
```

---

## 9. Reproducibility

To re-run this exact investigation and reproduce the evidence chain:
```bash
python3 scripts/run_pipeline.py https://example.com
```
