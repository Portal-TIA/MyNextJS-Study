# Docker 및 Prisma 명령어 가이드

이 문서는 프로젝트 개발에 필요한 Docker와 Prisma 주요 명령어들을 한국어로 정리한 가이드입니다.

## 1. Docker 명령어 (데이터베이스 관리)

이 프로젝트는 PostgreSQL을 데이터베이스로 사용하며, Docker Compose를 통해 실행됩니다.

- **컨테이너 실행 (백그라운드)**: 데이터베이스 서비스를 시작합니다.
  ```bash
  docker-compose up -d
  ```

- **컨테이너 중지 및 제거**: 실행 중인 데이터베이스 서비스를 중단하고 컨테이너를 제거합니다.
  ```bash
  docker-compose down
  ```

- **실행 상태 확인**: 현재 컨테이너들이 정상적으로 작동하는지 확인합니다.
  ```bash
  docker-compose ps
  ```

---

## 2. Prisma 명령어 (ORM 및 DB 마이그레이션)

Prisma는 데이터베이스 스키마 관리 및 Type-safe한 쿼리 작성을 위해 사용됩니다.

- **Prisma 클라이언트 생성**: `schema.prisma` 설정에 따라 소스 코드에서 사용할 클라이언트를 생성합니다.
  ```bash
  npx prisma generate
  ```

- **데이터베이스 마이그레이션**: 스키마 변경 사항을 데이터베이스에 적용하고, 클라이언트를 다시 생성합니다. (개발 환경 전용)
  ```bash
  npx prisma migrate dev
  ```

- **Prisma 스튜디오 실행**: 브라우저에서 데이터베이스의 데이터를 직접 확인하고 수정할 수 있는 GUI 도구를 엽니다.
  ```bash
  npx prisma studio
  ```

- **데이터베이스 동기화 (Introspection)**: 기존 데이터베이스 구조를 `schema.prisma` 파일로 불러옵니다.
  ```bash
  npx prisma db pull
  ```

- **데이터베이스 푸시**: 마이그레이션 기록을 생성하지 않고 스키마 변경 사항을 즉시 반영합니다. (프로토타이핑 단계에서 유용)
  ```bash
  npx prisma db push
  ```
