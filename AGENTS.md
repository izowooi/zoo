# AGENTS.md — zoo (Layer 2)

상위 지침은 `../AGENTS.md`(L1, `/Users/izowooi/git/AGENTS.md`)를 따른다. 하위 폴더에 `AGENTS.md`가 있으면 그 지침을 우선한다.

`zoo`는 소형 웹 토이를 모은 **공개 모노레포**다(`https://github.com/izowooi/zoo.git`, `main`에서 작업). 공개 저장소이므로 개인 경로·계정·비밀값이 커밋에 들어가지 않게 한다.

## 프로젝트

| 폴더 | 무엇 | 배포 주소 |
|---|---|---|
| `cat-spin` | cat-spin (spinzoo), Next.js | `spinzoo.pages.dev` |
| `ladder` | 사다리 (zooladder), Next.js | `zooladder.pages.dev` |

## 실행·검증

각 프로젝트 폴더에서 실행한다.

```sh
npm install
npm run dev     # 개발 서버
npm run lint
npm run build   # 커밋 전 확인
```

- 두 프로젝트의 `AGENTS.md`는 Next.js가 넣은 규칙이다. 이 버전의 Next.js는 기존 지식과 다를 수 있으니 코드를 쓰기 전에 `node_modules/next/dist/docs/`의 해당 문서를 읽는다.
- 배포는 Cloudflare Pages다. 배포 방식(Git 연동인지 수동인지)은 확인하지 못했다. Cloudflare CLI는 `m4-mini`에 있다(`~/git/TOOLING.md`).
- 프로젝트를 추가하거나 배포 주소가 바뀌면 위 표와 `~/git/PROJECTS.md`를 함께 고친다.
