## 언제 필요한가요

쪽지 그룹에서 음성 통화와 화면 공유를 쓰려면 필요해요. 설정하지 않으면 통화 기능은 꺼진 채로 있어요.

## 해야 할 것

1. 32자 이상의 무작위 문자열을 하나 만들어요.
   ```sh
   openssl rand -hex 32
   ```
2. `compose.yml`이 있는 폴더의 `.env`에 넣어요.
   ```sh
   LIVEKIT_API_SECRET=만든_값
   ```
3. `compose.yml`의 `services:` 아래에 `livekit` 서비스를 추가해요. `compose_example.yml` 아래쪽 주석을 풀어 쓰면 돼요.
   ```yaml
     livekit:
       restart: always
       image: livekit/livekit-server:v1.13.10
       environment:
         LIVEKIT_CONFIG: |
           port: 7880
           rtc:
             tcp_port: 7881
             udp_port: 7882
             use_external_ip: true
           keys:
             cherrypick: ${LIVEKIT_API_SECRET}
           webhook:
             api_key: cherrypick
             urls:
               - http://web:3000/livekit/webhook
       ports:
         - "7881:7881"
         - "7882:7882/udp"
       networks:
         - internal_network
         - external_network
   ```
4. `.config/default.yml`에 아래를 추가해요. `apiSecret`에는 1번에서 만든 값을 그대로 넣어요.
   ```yaml
   voiceCall:
     livekit:
       internalUrl: http://livekit:7880
       apiKey: cherrypick
       apiSecret: '만든_값'
   ```
5. 방화벽에서 `7881/tcp`와 `7882/udp`를 열어요.
6. 다시 시작해요.
   ```sh
   docker compose up -d
   docker compose restart web
   ```
7. 쪽지 그룹에서 통화에 들어가 두 사람이 서로의 소리를 들을 수 있는지 확인해요.

## 주의사항

- `.env`의 값과 `apiSecret`이 다르면 통화에 들어갈 수 없어요.
- CherryPick 서비스 이름이 `web`이 아니라면 `http://web:3000/livekit/webhook`의 `web`도 같이 바꿔 주세요.
- 통화 참가자에게는 서버의 실제 IP가 보여요. 도메인을 Cloudflare 프록시 뒤에 두었어도 마찬가지예요.
- 화면 공유는 업로드 대역폭을 많이 써요. 보는 사람이 늘수록 더 늘어나요. 회선이 넉넉하지 않다면 역할 정책에서 `화면 공유`를 제한해 주세요.
- 다른 서버의 통화에 참가하면 참가자의 IP가 그 서버에 보여요. 원하지 않으면 **제어판 → 일반 → 연합**에서 `다른 서버가 호스팅하는 통화에 참가 허용`을 꺼 주세요. 기본값은 켜짐이에요.
- 집이나 사무실처럼 공유기 안쪽에서 운영해서 포트를 열 수 없다면 [[음성 통화: Cloudflare TURN 설정 (선택)|음성-통화-Cloudflare-TURN-설정]]을 함께 해 주세요.
- 통화 기능을 끄려면 `.config/default.yml`의 `voiceCall` 블록을 지우거나 주석으로 돌리고 다시 시작하면 돼요.
