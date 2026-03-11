코인 가격 실시간 모니터링 프로젝트

이 문서는 CoinGecko API를 사용하여 비트코인(BTC)과 이더리움(ETH)의 가격을 실시간으로 가져오는 웹 페이지 제작 과정을 기록한 보고서입니다.

수행 단계 (Steps)

GitHub 계정 및 저장소 생성: whui0616 계정을 생성하고 프로젝트 관리를 위한 저장소를 만들었습니다.

API 조사: 무료로 가상자산 시세를 제공하는 CoinGecko의 simple/price 엔드포인트를 사용하기로 결정했습니다.

HTML/JS 개발:

fetch API를 사용하여 데이터를 비동기적으로 가져옵니다.

setInterval 함수를 사용하여 5초마다 데이터를 자동으로 갱신하도록 구현했습니다.

결과 확인: 실시간으로 변동되는 가격을 시각적으로 확인할 수 있도록 Tailwind CSS를 사용하여 UI를 구성했습니다.

사용 기술

HTML5, CSS3 (Tailwind CSS)

JavaScript (Vanilla JS)

CoinGecko API