# 마켓인 베타 (MarketIn Beta)

다양한 분야의 브랜드가 한국 시장 진입 마케팅 채널을 둘러보고 제안서를 요청할 수 있는 정적 사이트.

- 운영: Weird Sector
- 문의: info@weirdsector.co.kr
- 도메인: https://marketin.asknuggetdata.com

---

## 파일 구성

```
marketin-beta/
├── index.html          # 메인 페이지 (채널 라이브러리)
├── privacy.html        # 개인정보처리방침
├── nginx.conf.sample   # nginx 서버 블록 샘플
├── .gitignore
└── README.md
```

순수 정적 HTML/CSS/JS. 빌드 단계 없음.

---

## 배포 단계 (EC2 + nginx + Cloudflare DNS)

### 1. Git 리포 생성 및 푸시 (로컬)

```bash
cd marketin-beta
git init
git add .
git commit -m "마켓인 베타 — 초기 배포"
git branch -M main
git remote add origin git@github.com:<your-org>/marketin-beta.git
git push -u origin main
```

### 2. EC2에 클론

```bash
ssh ec2-user@<your-ec2-ip>
cd /var/www
sudo git clone git@github.com:<your-org>/marketin-beta.git
sudo chown -R www-data:www-data marketin-beta   # 또는 nginx 유저
```

### 3. nginx 서버 블록 추가

```bash
sudo cp /var/www/marketin-beta/nginx.conf.sample /etc/nginx/sites-available/marketin
sudo ln -s /etc/nginx/sites-available/marketin /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4. Cloudflare DNS

Cloudflare 대시보드 → 해당 도메인(asknuggetdata.com) → DNS:

| Type | Name      | Content (EC2 퍼블릭 IP) | Proxy   |
| ---- | --------- | ------------------------ | ------- |
| A    | marketin  | xxx.xxx.xxx.xxx          | 켜기 🟠 |

프록시(주황 구름)를 켜두면 Cloudflare가 HTTPS·캐시·DDoS 방어를 자동 처리합니다.
서버에서 별도 SSL 설정이 필요 없습니다.

### 5. 동작 확인

브라우저에서 https://marketin.asknuggetdata.com 접속 → 페이지가 뜨면 성공.

---

## 폼 제출 활성화 (FormSubmit 1회 인증)

제안서 요청 폼은 [FormSubmit](https://formsubmit.co)으로 info@weirdsector.co.kr에 자동 전송됩니다.

**첫 사용 시 한 번만**:

1. 배포 후 사이트에서 폼을 한 번 제출 (테스트용 정보로)
2. info@weirdsector.co.kr 메일함에 FormSubmit 인증 메일이 도착
3. 메일 안의 "Confirm Email" 링크 클릭
4. 이후 모든 폼 제출이 info@weirdsector.co.kr로 자동 전달됨

---

## 업데이트 흐름

콘텐츠나 디자인을 수정할 때:

```bash
# 로컬에서
git pull
# index.html 수정
git add . && git commit -m "변경 내용"
git push

# EC2에서
ssh ec2-user@<your-ec2-ip>
cd /var/www/marketin-beta
sudo git pull
```

자동 배포(GitHub Actions / webhook) 패턴을 다른 프로젝트에 쓰고 있다면
같은 방식으로 marketin도 붙일 수 있습니다.

---

## 베타 운영 체크리스트

- [ ] FormSubmit 인증 1회 처리 (위 5단계)
- [ ] info@weirdsector.co.kr 메일함 모니터 담당자 지정
- [ ] 영업일 내 회신 약속을 지킬 운영 프로세스 정렬
- [ ] privacy.html 내용 검토 및 보유기간·운영자 정보 확정
- [ ] 베타 데이터(채널 평점·브랜드 수 등 예시값) 안내 문구 검토
- [ ] (선택) 분석 도구 도입 — Plausible · Cloudflare Web Analytics 등
