# QR 리디렉션

`redirects.json`에 항목을 추가하면 목록 화면에 QR 코드가 표시됩니다.

```json
{
  "id": "event-info",
  "label": "행사 안내",
  "pageTitle": "행사 안내 | QR 리디렉션",
  "url": "https://example.com/event"
}
```

- `id`: QR 주소에서 사용하는 고정 식별자. 항목마다 고유하게 지정합니다.
- `label`: 리디렉션 페이지에 표시할 문구.
- `pageTitle`: 리디렉션 페이지의 브라우저 탭 제목. 생략하면 `QR 리디렉션`을 사용합니다.
- `url`: 이동할 `http` 또는 `https` 주소.

QR은 `사이트 주소/?id=event-info`로 연결됩니다. 목적지가 바뀌어도 `id`는 유지하고 `url`만 수정하면 됩니다.

정적 호스팅에 파일을 배포하면 사용할 수 있습니다. 로컬에서는 저장소 폴더에서 `python -m http.server 8000`을 실행한 뒤 `http://localhost:8000`을 여세요. QR 목록을 만들 때 QR 코드 라이브러리를 CDN에서 불러오므로 목록 화면에는 인터넷 연결이 필요합니다. 이미 생성·인쇄한 QR로 리디렉션할 때는 사이트 자체 외에 QR 라이브러리가 필요하지 않습니다.
