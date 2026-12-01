---
model_id: "tencent/WeMM-Video-4B-GGUF"
title: "WeMM Video 4B GGUF"
org: "tencent"
task: "video-text-to-text"
license: "apache-2.0"
params: ""
likes: 9
downloads: 13981
discovered_at: "2026-12-01"
created_at: "2026-11-17"
hf_url: "https://huggingface.co/tencent/WeMM-Video-4B-GGUF"
tags: ["gguf", "qwen3_5", "wemm", "multimodal", "video", "audio", "quantized", "video-text-to-text", "custom_code", "en", "zh", "arxiv:2611.26409", "base_model:tencent/WeMM-Video-4B", "base_model:quantized:tencent/WeMM-Video-4B", "license:apache-2.0", "region:us"]
reason: "new, updated, surge"
---

## 왜 주목받는가

최근 60일 내 최초 공개된 신규 모델입니다. 최근 14일 내 의미 있는 갱신이 있었습니다. 최근 7일 사이 좋아요·다운로드가 급증했습니다. 이 기준에 해당해 선정했습니다. 좋아요 9개, 다운로드 13,981회(수집 시점 2026-12-01). 급상승 근거(7일 전 2026-11-22 스냅샷 대비): 좋아요 6→9(+50.0%), 다운로드 2,138→13,981(+553.9%). 이전 모델 tencent/WeMM-Video-2B-GGUF(파라미터 정보 없음, 다운로드 18,800) 대비 이번 모델은 파라미터 비교 정보 없음, 다운로드 25.6% 감소, 라이선스 동일(apache-2.0).

## 핵심 스펙

| 항목 | 값 |
| --- | --- |
| 태스크 | `video-text-to-text` |
| 파라미터 | 정보 없음 |
| 라이선스 | apache-2.0 |
| 최초 등록일 | 2026-11-17 |
| 좋아요 | 9 |
| 다운로드 | 13,981 |

## 요약

This repository contains the **GGUF Q4_K_M** bundle of [WeMM-Video-4B](https://huggingface.co/tencent/WeMM-Video-4B) for the WeMM native runtime. WeMM-Video is a Chinese–English bilingual family for joint audio-visual understanding and reasoning. It accepts text, images, audio, and video and generates text responses.

The Q4_K_M recipe protects selected attention and input/output tensors in BF16. See the [precision scope](scope.json) and [bundle manifest](manifest.json). Keep all three GGUF files at the same Hub revision.

Build the [WeMM native runtime](https://github.com/Tencent/WeMM-Video/b…

## 라이선스

apache-2.0 — 상업 이용 가능

## 관련 모델

- [AuK](../tencent__AuK/)
- [AuK Flash](../tencent__AuK-Flash/)
- [ContextPilot 14B](../tencent__ContextPilot-14B/)
- [WeMM Video 35BA3B](../tencent__WeMM-Video-35BA3B/)
- [WeMM Video 2B GGUF](../tencent__WeMM-Video-2B-GGUF/)
- [WeMM Video 2B](../tencent__WeMM-Video-2B/)
