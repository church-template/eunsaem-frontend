📝 현재 문제점
---

- Vercel Hobby 플랜의 Fluid Active CPU 한도(4시간)를 넘어 계정 일시정지 예고를 받았습니다. 일시정지되면 사이트가 503으로 내려갑니다.
- Vercel Pro는 월 $20이고, 현재 사용량은 Cloudflare Workers Paid(월 $5) 포함량 안에 들어옵니다.
- 백엔드가 있는 OCI 서버는 메모리 1GB라 프론트를 함께 올릴 수 없습니다.

🛠️ 해결 방안 / 제안 기능
---

- 프론트 배포를 Vercel에서 Cloudflare Workers로 옮깁니다. Next.js는 OpenNext Cloudflare 어댑터(`@opennextjs/cloudflare`)로 빌드합니다.
- ISR 캐시는 R2, 태그 기반 즉시 갱신(`revalidateTag`)은 D1, 시간 기반 재검증은 Durable Objects 큐를 씁니다.
- 도메인과 API 주소는 그대로라 백엔드 CORS 설정은 바뀌지 않습니다.

⚙️ 작업 내용
---

- `@opennextjs/cloudflare`, `wrangler` 개발 의존성 추가
- `wrangler.jsonc`, `open-next.config.ts` 추가 (R2, D1, 큐, 이미지 바인딩)
- 배포 워크플로우(`.github/workflows/vercel-deploy.yaml`)의 Vercel 단계를 OpenNext 빌드와 `wrangler deploy`로 교체
- 환경변수를 Vercel에서 GitHub Variables/Secrets로 이전
- `*.workers.dev` 시험 배포로 Worker 크기, ISR, 로그인, 이미지 확인
- 확인 뒤 도메인을 Worker로 전환하고 Vercel 프로젝트 정리

🙋‍♂️ 담당자
---

- 프론트엔드: EM-H20
