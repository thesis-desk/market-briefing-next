# AI Factory · Vera Rubin NVL72

미국 100MW급 가상 캠퍼스입니다. 공급사는 계약·인증·제품 등 공개 사례이며 이 시설에 납품한다는 뜻은 아닙니다. 랙에 포함된 부품은 중복 합산하지 않습니다.

800V DC는 NVIDIA DSX 로드맵을 적용한 가상 배전안입니다. 면적과 비용은 480V AC 설계 113을 참고한 기존 가정이며, 직류 전환 비용과 효율 변화는 반영하지 않았습니다.

[3D 페이지](https://thesis-desk.github.io/market-briefing-next/dc/factory/) · [44초 투어](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=1)

- 0초 · [18만 ㎡의 부지](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=0) · 100MW급 가상 캠퍼스  ·  단층 건물 3동

- 8.595초 · [건물 한 동의 단면](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1) · 10,404㎡ 중 전산실 1,530㎡  ·  14.7%

- 13.496초 · [전산실 안으로](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4) · 800V DC 분배 예시  ·  머리 위의 전력선과 냉각수 배관

- 20.397초 · [Vera Rubin NVL72](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&detail=3) · 연산 트레이 18장  ·  GPU 72개  ·  스위치 트레이 9장

- 27.299초 · [한 장에 담긴 연산 장치](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=1) · Vera CPU 2개와 Rubin GPU 4개  ·  냉각판 분리 예시

- 35.328초 · [Rubin GPU의 내부](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=8) · 연산 다이 2개  ·  HBM4 288GB  ·  간격을 확대한 구조도

## 송전선에서 GPU까지

[한국어 해설판](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power) · [1080p MP4](https://github.com/thesis-desk/market-briefing-next/releases/download/ai-factory-cycles-ko-v1/AI-Factory-Cycles-KO-1080p.mp4) · [음성](https://thesis-desk.github.io/market-briefing-next/factory/grid-to-gpu.ko.mp3) · 한국어 합성 음성 · Supertonic 3 M4

미국의 230/34.5 kV 수전 사례와 NVIDIA의 중앙 정류 제안을 연결한 가상 설계입니다. 800 V DC를 랙 부근에서 54 V DC로 낮추는 구성이며 480 V AC의 UPS 경로는 별도 비교입니다. 기판의 부품 배치와 수량, MLCC 전압 파형은 설명용 예시입니다.

### [0:00 송전선에서 GPU까지](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=0)

미국 버지니아의 한 변전소 설계를 참고한 가상의 데이터센터입니다.

송전선에서 받는 전기는 23만 볼트입니다. 그런데 왜 AI 데이터센터에서는 800볼트가 화제일까요?

베라 루빈 랙 안의 GPU까지, 전기가 가는 길을 따라가 보겠습니다.

근거 · [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

### [0:20 전기가 들어오는 곳](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=20.846)

철탑을 따라온 전선이 울타리 안으로 들어옵니다. 외부 전력을 받는 수전 변전소죠.

같은 전력을 보낼 때 전압을 높이면 전류를 줄일 수 있습니다. 전선에서 열로 잃는 에너지도 줄어들죠.

전기는 먼저 차단기를 거쳐 갑니다. 고장으로 과도한 전류가 흐르면 문제가 생긴 회로를 끊어 줍니다.

그 옆에 굵은 절연 기둥이 솟아 있는 장비가 변압기입니다. 이 기둥을 통해 전기가 탱크 안으로 들어갑니다.

근거 · [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [transformer](https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL4.pdf#page=48) [breakerPhoto](https://www.hitachienergy.com/products-and-solutions/high-voltage-switchgear-and-breakers/air-insulated-switchgear/dead-tank-circuit-breaker-245-kv) [yardPlan](https://psc.ky.gov/pscecf/2024-00050/tosterloh%40sturgillturner.com/08252025071143/2g_Appendix_G_Noise_Analysis_Report.pdf#page=34)

### [0:50 변압기의 두 코일](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=50.626)

안을 열어 볼까요? 철심에 감긴 두 코일이 보입니다.

한쪽 코일로 교류가 흐르면 철심 속 자기장이 계속 변합니다. 그 영향으로 반대편 코일에도 전압이 생깁니다.

나가는 쪽 코일은 감은 횟수가 더 적습니다. 그래서 이곳에선 23만 볼트가 3만 4,500볼트로 낮아집니다.

아직은 교류입니다. 중압 배전반이 이 전기를 여러 회로로 나눠 건물마다 따로 보냅니다.

근거 · [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [windings](https://assets.siemens-energy.com/dam/ed013c5e-da8b-43b4-a553-b05800968d44/GEAFOL-CARECO-operational-manual-updated-pdf_Original%20file.pdf#page=8) [trafoCut](https://kolektor-etra.si/wp-content/assets/files/Etra_tehnicni_katalog_ANG_06_2018_WEB.pdf#page=13) [mvGear](https://www.eaton.com/content/dam/eaton/products/design-guides---consultant-audience/eaton-vacclad-w-38kv-metal-clad-mv-switchgear-design-guide-dg022007en.pdf#page=4) [mvPhoto](https://www.eaton.com/us/en-us/catalog/medium-voltage-power-distribution-control-systems/vacclad-w-38-kv-42-wide-metal-clad-medium-voltage-switchgear.html)

### [1:19 800 V 직류가 만들어지는 곳](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=79.016)

이제 전력센터 안으로 들어갑니다. 여기서는 엔비디아가 제안한 중앙 정류 방식을 살펴보겠습니다.

건물 가까이에서 변압기가 정류기에 맞춰 전압을 한 번 더 낮춥니다.

정류기는 방향이 번갈아 바뀌는 교류를 한 방향으로 흐르는 직류로 바꿉니다. 여기서 800볼트 직류가 나옵니다.

여러 정류기의 출력을 한곳에 모으는 굵은 도체를 모선이라고 합니다. 배터리도 변환기를 거쳐 이 모선에 연결됩니다.

GPU가 한꺼번에 계산을 시작하면 전력 수요가 갑자기 커집니다. 이때 배터리가 부족한 전력을 보탤 수 있습니다.

근거 · [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/)

### [1:57 정전이 되면 무슨 일이 생길까](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=117.216)

그럼 정전이 되면 어떻게 될까요? 이번에는 480볼트 교류를 쓰는 별도의 설계와 비교해 보겠습니다.

이 장비가 무정전 전원 장치, UPS입니다. 안에서 정류기가 교류를 직류로 바꿉니다.

인버터는 이 직류로 안정된 교류를 만들어 서버 쪽으로 보냅니다. 두 장비 사이에 배터리가 연결돼 있죠.

외부 전원이 끊기면, 인버터는 곧바로 배터리에서 전기를 받습니다. 그사이에 비상 발전기가 시동을 겁니다.

발전기의 전압과 주파수가 안정되면 자동 절체기가 UPS의 입력을 발전기 쪽으로 바꿉니다.

이 방식에선 랙에 설치된 전원 선반이 교류를 받아 54볼트 직류로 바꿉니다.

근거 · [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html) [generator](https://www.eaton.com/de/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/six-considerations-to-achieving-generator-ups-harmony.html) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

### [2:41 전산실 천장의 전력 통로](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=161.126)

다시 800볼트 직류를 따라가 보죠. 전산실 천장을 올려다보세요.

랙 위를 길게 지나는 금속 덕트가 보이시나요? 그 안에 전기가 흐르는 금속 막대가 있습니다.

이 통로가 버스웨이입니다. 이 설계에선 분기함 네 개가 케이블을 하나씩 뻗어 한 랙에 전력을 보냅니다.

근거 · [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [dcRow](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory)

### [3:01 왜 800 V로 보낼까](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=181.036)

랙 하나에 188킬로와트를 보낸다고 해 보죠. 변환 손실을 무시하면 800볼트에서 필요한 전류는 235암페어입니다.

같은 전력을 54볼트로 보내려면 전체 전류가 약 3,500암페어로 커집니다. 거의 열다섯 배죠.

그래서 먼 구간은 높은 전압으로 보내고, 랙 바로 옆이나 안에서 직류 변환기로 전압을 낮춥니다.

근거 · [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3)

### [3:26 랙 뒤편의 전력 분배](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=206.066)

여기선 54볼트로 낮추는 예를 보겠습니다. 랙 뒤에 세로로 뻗은 도체가 전력을 나눠 주는 버스바입니다.

각 연산 트레이의 전원 접점이 이 버스바에 맞닿습니다. 여러 층이 전기를 나란히 받아 쓰는 구조죠.

한 층을 앞으로 꺼내 보겠습니다. 이 서랍 하나를 컴퓨트 트레이라고 합니다.

근거 · [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

### [3:47 한 장의 컴퓨트 트레이](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=227.596)

뒤쪽에는 전원 접점과 데이터 커넥터, 그리고 냉각수가 드나드는 연결구가 있습니다.

덮개와 냉각판을 들어 올리면 베라 CPU 두 개와 루빈 GPU 네 개가 드러납니다.

이런 트레이가 한 랙에 18장입니다. 한 장에 네 개씩, GPU가 모두 72개죠.

근거 · [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [trayLid](https://docs.nvidia.com/dgx/dgxvr-service-manual/compute-battery-replacement.html)

### [4:07 GPU들이 대화하는 방법](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=247.266)

그런데 GPU끼리는 계산한 결과를 어떻게 주고받을까요? 이번에는 전원 옆의 데이터 커넥터를 따라가 보죠.

한 GPU에서 나온 신호가 랙 뒤쪽의 구리 케이블을 따라 가운데 스위치 트레이로 갑니다.

여기서 NVSwitch가 신호를 받아 다른 GPU로 보냅니다. 이렇게 GPU들을 잇는 통신망이 NVLink입니다.

반면 앞쪽의 광케이블을 따라가면 네트워크 스위치를 거쳐 다른 랙과도 데이터를 주고받을 수 있습니다.

근거 · [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [nv6](https://www.nvidia.com/en-us/data-center/nvlink/) [dgxNetwork](https://docs.nvidia.com/dgx/dgxvr-user-guide/networking.html)

### [4:38 전기가 열이 된 뒤](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=278.756)

전기가 쓰이고 나면 대부분 열로 바뀝니다. 칩에 밀착된 금속 냉각판, 콜드플레이트가 이 열을 받아 냅니다.

냉각판 속 좁은 통로로 액체가 흐르면서 열을 가져갑니다. 칩과 액체 사이에는 얇은 금속 벽이 있습니다.

따뜻해진 액체는 랙 뒤쪽 회수관에 모여 냉각수 분배 장치로 돌아갑니다.

안에 있는 열교환기를 펼쳐 보죠. 금속판 양쪽으로 두 종류의 액체가 흐릅니다. 두 액체는 섞이지 않고 열만 건너갑니다.

건물 쪽으로 넘어온 열은 실외 냉각기에서 바람에 실려 나갑니다. 펌프는 식은 냉각액을 다시 랙으로 보냅니다.

근거 · [platePhoto](https://www.alfalaval.com/globalassets/documents/local/united-states/heat-transfer/gasketed-plate-and-frame-heat-exchangers/alfa-laval---gphe-catalog-2022.pdf#page=6) [cduPlan](https://www.vertiv.com/4a1ac5/globalassets/shared/vertiv-liebert-xdu1350-coolant-distribution-unit_application-and-planning-guide_sl-71309.pdf#page=35) [plateFrame](https://www.alfalaval.com/en-gb/products/heat-transfer/plate-heat-exchangers/gasketed-plate-and-frame-heat-exchangers/) [dryPlan](https://www.evapco.com/sites/evapco.com/files/2026-05/EA26MRKT_AB_V2_WEB.pdf#page=7)

### [5:18 연산 보드의 전원부](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=318.316)

마지막으로 연산 보드에 들어온 54볼트 직류를 따라가 보죠. 칩에 이 전압을 그대로 걸 수는 없습니다.

두 GPU 아래에 보이는 검은 기판이 고다층 인쇄회로기판입니다. 여러 층의 구리 배선이 전력과 신호를 전달하죠.

칩 가까이에 있는 전압 조정기가 전압을 더 낮추고, 연산량이 달라져도 필요한 전압을 유지합니다.

회색 부품은 인덕터입니다. 전원 회로의 스위치가 켜지고 꺼질 때, 전류가 급격히 변하는 걸 막아 줍니다.

그런데 GPU가 갑자기 더 많은 전류를 요구하면 어떨까요?

이 작은 부품이 적층 세라믹 콘덴서, MLCC입니다. 저장한 전기를 빠르게 공급해 전압이 떨어지는 폭을 줄입니다.

근거 · [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [isuBoard](https://www.petasys.com/kor/product/server.jsp) [ttmBoard](https://www.ttm.com/en/markets-we-serve/computing/capabilities) [mpsVr](https://media.monolithicpower.com/investor-relations/events/MPS_Investor_Overview_Q3_2026.pdf#page=18) [ifxVr](https://www.infineon.com/products/power/dc-dc-converters/integrated-power-stages) [tdkCoil](https://product.tdk.com/en/techlibrary/applicationnote/howto_power-inductors.html) [murataCap](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter03-p3) [semAi](https://www.samsungsem.com/global/product/application/ai-server.do)

### [6:03 GPU 패키지 안쪽](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=363.292)

이제 루빈 GPU 한 개를 열어 보겠습니다. 가운데 보이는 실리콘 두 조각이 하나의 GPU로 작동합니다.

그 둘레에 층층이 쌓인 고대역폭 메모리가 계산에 필요한 데이터를 빠르게 공급합니다.

그 아래 초록색 패키지 기판을 보세요. 바닥에 줄지어 있는 작은 납땜 볼이 패키지와 연산 보드를 잇습니다.

가장자리에도 MLCC가 있죠. 칩에 가까워야 전류가 오가는 길이 짧아집니다.

송전선의 23만 볼트 교류에서, 전산실의 800볼트 직류로, 그리고 랙 안의 54볼트를 거쳐 칩까지.

이 전기로 GPU 안의 트랜지스터가 수없이 켜지고 꺼집니다. 이 작은 스위치들이 AI의 계산을 만들어 냅니다.

근거 · [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [pkg](https://www.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_WLSI) [rubinArchitecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) [hbm12](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx) [semBga](https://www.samsungsem.com/global/product/substrate/package-substrate/fcbga.do) [murataCap](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter03-p3) [semAi](https://www.samsungsem.com/global/product/application/ai-server.do)

### [6:50 100MW면 GPU가 몇 개일까](https://thesis-desk.github.io/market-briefing-next/dc/factory/#cinema=power&t=410)

그럼 이 GPU가 데이터센터 한 곳에 몇 개나 들어갈까요? 여기서는 IT 장비에 쓸 수 있는 전력을 100메가와트로 잡았습니다.

연산 랙 한 대가 쓰는 전력은 약 188킬로와트입니다. 전산실 한 곳에 연산 랙 54대와 통신 랙 32대를 두면, 약 11메가와트가 필요합니다.

건물 세 동에 전산실이 세 곳씩, 모두 아홉 곳입니다. 연산 랙 486대에 통신 랙을 더하면 총 774대입니다.

GPU는 연산 랙에만 들어갑니다. 한 대에 72개씩, 이 캠퍼스에서 함께 계산하는 GPU는 모두 34,992개입니다.

근거 · [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2)

## 기본 가정

800V DC 예시에서는 변환 선반 4개가 각각 한 분기에서 전력을 받고 54V 출력을 랙 뒤 중앙 버스바에 모읍니다. 트레이 중앙의 클립이 이 버스바에 맞물립니다. 188kW를 균등 분담하면 손실 제외 회로당 약 59A이며, 한 분기가 멈추면 나머지 세 회로가 각각 약 78A를 부담하는 가정입니다.

## IT 용량 100 MW 기준 장비 수

Max-Q 가상 배치 · 연산 랙과 통신 랙의 IT 전력 기준. 냉각과 전력 변환 손실은 별도.

| 범위 | 연산 랙 | 통신 랙 | 합계 | Rubin GPU | IT 전력 |
|---|---:|---:|---:|---:|---:|
| 전산실 1곳 | 54 | 32 | 86 | 3888 | 11.032 MW |
| 캠퍼스 전체 | 486 | 288 | 774 | 34992 | 99.288 MW |

GPU는 연산 랙 486대에만 대당 72개씩 집계합니다. 전산실마다 연산 랙당 188 kW, 통신 랙 전체에 880 kW를 가정했습니다.

부지 180000㎡ · 전산실 9곳 · 홀당 연산 랙 54대와 통신 랙 32대. IT 전력 99.288 MW · 연산 랙 486대 · GPU 34992개.

설계 구분은 800 V DC · 중앙 정류 가정과 별도 사이드카 시연 · 2027년 DSX 로드맵 / 480 V AC · 설계 113과 DGX 전원 선반 · 예산 기준입니다. 아래 장비명과 번호는 설명용이며 개별 현장의 배선도가 아닙니다.

Rubin GPU 한 개에는 연산 다이 2개와 HBM4 288GB가 있습니다. [NVL72 제품표](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)의 19.2TB/s와 [GPU 아키텍처 해설](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)의 최대 22TB/s는 출처를 구분합니다.

## 00 · 전체 조감도

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=0)

전력망 → 데이터센터 → GPU → 토큰

미국 100MW급 가상 캠퍼스에서 800V 직류 배전부터 Rubin GPU가 첫 토큰을 만드는 순간까지 따라갑니다.

미국에 신설하는 가상의 Vera Rubin NVL72 캠퍼스입니다. Schneider Electric의 설계 113을 바탕으로 전산실 9곳에 각각 연산 랙 54대와 네트워크 랙 32대를 두었습니다. 각 전산실에 연산 랙 2대분의 자리를 남겼습니다.

가상 부지 · 항공사진에서 건물과 옥외 설비의 구역 구분을 참고했습니다. 미국 100MW급 가상 캠퍼스의 영역별 면적은 계산값입니다. 도로·탱크·장비의 위치와 대수는 가정입니다.

**부지 → 전산실**  
계산 · IT 한도는 연산·통신 장비에 쓸 수 있는 전력입니다. 이 모형에서는 홀마다 56자리 중 54자리만 채웁니다. 냉각과 변환 손실은 건물 전력으로 별도 계산합니다. [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf)

확인할 점 · 랙 486대를 5년에 상각하면 IT 감가상각이 한 달 약 6,900만 달러입니다. 전력 인입이 서버 인도보다 한 달 늦을 때마다 그만큼을 매출 없이 씁니다. 발표 용량이 아니라 실제 가동 용량과 그 날짜를 봅니다.

근거 · [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [land](https://www.prnewswire.com/news-releases/databank-purchases-85-acres-of-land-in-northern-virginia-for-new-data-center-campus-301984963.html) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [epoch](https://epoch.ai/data/ai-chip-sales-documentation/methodology) [safra](https://oespecialista.safra.com.br/wp-content/uploads/2026/04/PROSPECT-34881-1.pdf#page=14) [cost](https://ir.cushmanwakefield.com/news/press-release-details/2026/Cushman--Wakefield-Releases-2026-Data-Center-Development-Cost-Guide-Citing-21-Rise-in-Per-MW-Construction-Costs/default.aspx) [aerial](https://datacenters.google/intl/ja_ALL/discover-more/photo-gallery/)

## 01 · 부지

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1)

전산실 1곳 510㎡ × 9곳 = 4,590㎡

회청색은 건물 세 동입니다. 부지 18만㎡ 중 17.34%를 차지합니다. 그 안에 민트색으로 표시한 아홉 곳이 서버와 통신 장비를 둔 전산실입니다.

IT 부하는 서버·통신·저장 장비가 쓰는 전력입니다. 시설 전체에는 냉각기와 전력 변환 손실까지 더해집니다. IT 부하 100MW에서 같은 순간의 전력 비율을 1.2로 가정하면 약 120MW가 필요합니다. 냉각 방식에 따라 물과 외기 조건도 달라집니다.

가상 부지 · 항공사진에서 건물과 옥외 설비의 구역 구분을 참고했습니다. 미국 100MW급 가상 캠퍼스의 영역별 면적은 계산값입니다. 도로·탱크·장비의 위치와 대수는 가정입니다.

[건물 내부](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1) · 한 동에 전산실 세 곳이 1,530㎡를 차지합니다. 나머지 8,874㎡는 전력과 냉각을 공급하고 장비를 옮기고 관리하는 공간입니다. Schneider Electric 설계 113의 IT 면적을 한 곳당 약 510㎡로 잡았습니다. 전체 공간을 단층 건물로 가정했습니다. 나머지 구역은 공개 인허가 도면의 용도와 동선을 참고해 배치한 예시입니다. 각 구역의 비율과 장비 수는 현장마다 달라집니다. 벽과 기둥은 해당 구역 면적에 포함했습니다.

### 건물 한 동의 용도별 면적

단층 한 동의 가상 구획입니다. 실측 면적이나 업계 표준 비율이 아닙니다.

204 × 51m · 10404㎡ 중 전산실 밖 8874㎡

| 용도 | 면적(㎡) | 한 동에서 차지하는 비율 | 역할 |
|---|---:|---:|---|
|[전산실](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=hall)|1530|14.7%|서버·통신 랙과 내부 통로|
|[전기실](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=powerRoom)|2652|25.5%|전력 변환·분배와 예비 전원|
|[기계실](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=pumpRoom)|2652|25.5%|냉각수 순환과 열교환|
|[설비 복도](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=serviceLane)|1632|15.7%|장비 이동과 배관 점검|
|[통신·관제](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=operations)|969|9.3%|외부 회선 연결과 상태 감시|
|[반입·정비](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=1&detail=1&room=receiving)|969|9.3%|하역·검수와 부품 보관|

**전산실 → 랙**  
계산 · 30m × 17m 공간에 연산 랙 둘레의 통로, 네트워크 랙과 냉각 장치를 함께 둡니다. 단층으로 가정한 전산실 면적은 부지의 2.55%입니다. 같은 건물도 층수와 밀도에 따라 비율이 달라집니다. [land](https://www.prnewswire.com/news-releases/databank-purchases-85-acres-of-land-in-northern-virginia-for-new-data-center-campus-301984963.html) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2)

확인할 점 · 전산실은 부지의 2.55%여서 땅 넓이는 제약이 아닙니다. IT 99.3MW에 전력 비율 1.2를 놓으면 인입 약 120MW가 필요하고, 전력회사가 단계별로 내주는 용량이 이보다 작으면 그 차이만큼 전산실이 빕니다. 공급 개시일과 단계별 인입 용량을 면적보다 먼저 봅니다.

관련 기업 코드 · DLR

근거 · [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [land](https://www.prnewswire.com/news-releases/databank-purchases-85-acres-of-land-in-northern-virginia-for-new-data-center-campus-301984963.html) [cost](https://ir.cushmanwakefield.com/news/press-release-details/2026/Cushman--Wakefield-Releases-2026-Data-Center-Development-Cost-Guide-Citing-21-Rise-in-Per-MW-Construction-Costs/default.aspx) [aerial](https://datacenters.google/intl/ja_ALL/discover-more/photo-gallery/) [floorPlan](https://www.mississauga.ca/wp-content/uploads/2026/01/08125339/Floor-Plan-01-Data-Centre-OZ-25-21-W9-December-2025.pdf) [floorUtah](https://www.utah.gov/pmn/files/1071829.pdf#page=30)

## 02 · 변전소

### [800 V DC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2)

송전 230 kV AC → 변압기 → 34.5 kV AC

미국 버지니아 사례를 따라 230,000V 교류를 받는다고 가정했습니다. 옥외 변압기는 34,500V 교류로 낮춰 구내 전력센터로 보냅니다.

800V 직류를 쓰는 시설도 외부 송전망에서 받을 때는 고압 교류입니다. 옥외 변전소의 예시는 미국 전력회사의 실제 신청서를 참고한 가정입니다.

변전소 예시 · 230/13.8 kV 변압기 외형도에서 부싱·보존 탱크·방열기 배치를 참고했습니다. 이 장면의 230/34.5 kV는 White Oak 사례의 전압입니다. 기기 크기와 대수, 선로는 예시이며 설치 도면으로 쓸 수 없습니다.

[변압기](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&detail=1) · 줄지어 선 절연체 위로 전선이 들어갑니다. 내부의 두 코일은 철심을 통해 에너지를 전달하고, 양쪽의 얇은 방열판이 변압기에서 생긴 열을 내보냅니다.

[철심과 권선](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&detail=2) · 세 기둥에 두 권선을 각각 감습니다. 바깥 1차 권선에 교류를 걸면 철심 속 자기장이 변하고, 덜 감은 안쪽 2차 권선에는 낮은 전압이 생깁니다. 두 권선은 절연되어 있습니다. 미국 개척국의 내철형 구조도와 Siemens Energy·Kolektor Etra의 제작 사진을 대조했습니다. 가운데는 철심, 오른쪽은 바깥 권선까지 잘라 보입니다. 절연유와 탱크, 탭 전환 장치는 생략했습니다. 전압은 부지 가정이며 보이는 원판 수, 결선, 도체 단면과 위치는 설명용입니다.

[중압 배전반](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&detail=3) · 왼쪽 인입반이 변압기에서 받은 교류를 공통 모선에 연결합니다. 그 옆 세 면이 건물별로 전력을 나누는 인출반입니다. 한 회로를 분리해도 다른 건물에는 전력을 보낼 수 있습니다. 한 면의 외함은 Eaton 설계서의 폭 1,066.8 mm, 높이 2,413 mm, 깊이 3,158.8 mm를 참고했습니다. 38 kV는 기기 등급이고 가상 부지의 운전 전압은 34.5 kV입니다. 한 면씩 건물 세 곳에 배정한 배치와 계전기·표시등의 위치는 예시입니다.

### [480 V AC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&power=ac)

송전 230 kV → 구내 배전 34.5 kV → 건물 480 V

이 캠퍼스는 버지니아 사례를 따라 230,000V 교류를 받는다고 가정했습니다. 옥외 변압기에서 34,500V로, 건물 앞 변압기에서 다시 480V로 낮춥니다.

발전소에서 생산한 전기는 전력망을 거쳐 부지로 들어옵니다. 변압기는 전압을 바꾸고, 개폐장치는 점검할 구간이나 고장 난 회로를 분리합니다. 여기서는 외부에서 전력을 구매하므로 전용 발전소의 건설비는 제외했습니다.

변전소 예시 · 230/13.8 kV 변압기 외형도에서 부싱·보존 탱크·방열기 배치를 참고했습니다. 이 장면의 230/34.5 kV는 White Oak 사례의 전압입니다. 기기 크기와 대수, 선로는 예시이며 설치 도면으로 쓸 수 없습니다.

[변압기](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&power=ac&detail=1) · 줄지어 선 절연체 위로 전선이 들어갑니다. 내부의 두 코일은 철심을 통해 에너지를 전달하고, 양쪽의 얇은 방열판이 변압기에서 생긴 열을 내보냅니다.

[철심과 권선](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&power=ac&detail=2) · 세 기둥에 두 권선을 각각 감습니다. 바깥 1차 권선에 교류를 걸면 철심 속 자기장이 변하고, 덜 감은 안쪽 2차 권선에는 낮은 전압이 생깁니다. 두 권선은 절연되어 있습니다. 미국 개척국의 내철형 구조도와 Siemens Energy·Kolektor Etra의 제작 사진을 대조했습니다. 가운데는 철심, 오른쪽은 바깥 권선까지 잘라 보입니다. 절연유와 탱크, 탭 전환 장치는 생략했습니다. 전압은 부지 가정이며 보이는 원판 수, 결선, 도체 단면과 위치는 설명용입니다.

[중압 배전반](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=2&power=ac&detail=3) · 왼쪽 인입반이 변압기에서 받은 교류를 공통 모선에 연결합니다. 그 옆 세 면이 건물별로 전력을 나누는 인출반입니다. 한 회로를 분리해도 다른 건물에는 전력을 보낼 수 있습니다. 한 면의 외함은 Eaton 설계서의 폭 1,066.8 mm, 높이 2,413 mm, 깊이 3,158.8 mm를 참고했습니다. 38 kV는 기기 등급이고 가상 부지의 운전 전압은 34.5 kV입니다. 한 면씩 건물 세 곳에 배정한 배치와 계전기·표시등의 위치는 예시입니다.

**송전망 → 수전 변압기**  
설계 가정 · 같은 전력을 보낼 때 전압이 높을수록 필요한 전류가 줄어듭니다. 전선에서 열로 잃는 전력은 전류의 제곱에 비례합니다. 버지니아 White Oak 신청서의 전압 조합을 이 가상 부지에 적용했습니다. 현장마다 다릅니다. [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [transformer](https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL4.pdf#page=48)

**수전 변압기 → 중압 배전반**  
설계 가정 · 교류가 1차 코일을 흐르면 철심 속 자기장이 반복해서 변합니다. 이 변화가 2차 코일에 전압을 만듭니다. 2차 권선 수를 줄이면 전압은 내려가고 같은 전력에서 전류는 커집니다. 전기는 여전히 교류입니다. [transformer](https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL4.pdf#page=48) [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195)

**800 V DC · 중압 배전반 → 전력센터**  
설계 가정 · 전력망에서 받는 전기는 여전히 교류입니다. 여기서는 34.5 kV 교류를 캠퍼스의 전력센터까지 보내는 안을 가정합니다. 800V 직류 구간은 정류기를 지난 다음부터입니다. [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/)

**480 V AC · 중압 배전반 → 건물 변압기**  
설계 가정 · 멀리 있는 건물까지 저전압으로 전력을 보내면 굵은 도체가 더 많이 필요합니다. 구내에서는 중압을 유지합니다. 배전반이 건물별로 회로를 나누고 차단기가 고장 구간을 분리합니다. [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf)

**480 V AC · 건물 변압기 → ATS**  
공개 자료 · 설계 113의 IT 경로마다 3.75MVA 변압기가 있습니다. 건물 쪽 전압은 3상 선간 480V, 주파수는 60Hz입니다. MVA는 전압과 전류로 본 용량이고 MW는 실제 소비하는 유효전력입니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2)

확인할 점 · 수전·배전은 6.22억 달러로 투자비의 10.5%지만, 주문 제작하는 변압기의 제작·시험·운송 가운데 하나가 밀리면 나머지 89.5%가 가동을 기다립니다. 금액 비중보다 납기가 이 장면의 변수입니다.

관련 기업 코드 · 298040, 267260, 010120

근거 · [grid](https://www.dominionenergy.com/-/media/content/about/power-line-projects/white-oak/pdfs/application-volume-1-of-3-part-1of2-2023-whiteoak.pdf#page=195) [transformer](https://www.energy.gov/sites/default/files/2026-04/DOE-HDBK-1011-92_VOL4.pdf#page=48) [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf) [bank](https://www.bancaditalia.it/pubblicazioni/qef/2026-1006/QEF_1006_26.pdf?language_id=1#page=38) [yardPhoto](https://www.daelimtransformer.com/220kv-transformer.html) [yardPlan](https://psc.ky.gov/pscecf/2024-00050/tosterloh%40sturgillturner.com/08252025071143/2g_Appendix_G_Noise_Analysis_Report.pdf#page=34) [breakerPhoto](https://www.hitachienergy.com/products-and-solutions/high-voltage-switchgear-and-breakers/air-insulated-switchgear/dead-tank-circuit-breaker-245-kv) [gridPhoto](https://www.imsilkroad.com/p/540419.html) [trafoCut](https://kolektor-etra.si/wp-content/assets/files/Etra_tehnicni_katalog_ANG_06_2018_WEB.pdf#page=13) [trafoAssembly](https://assets.siemens-energy.com/dam/6813d44e-8a11-47a5-bef3-b13a00f783df/Power-Transformers-Brochure_SE-Final-pdf_Original%20file.pdf#page=5) [trafoCore](https://www.usbr.gov/tsc/techreferences/mands/mands-pdfs/Trnsfrmr.pdf#page=21) [mvGear](https://www.eaton.com/content/dam/eaton/products/design-guides---consultant-audience/eaton-vacclad-w-38kv-metal-clad-mv-switchgear-design-guide-dg022007en.pdf#page=4) [mvPhoto](https://www.eaton.com/us/en-us/catalog/medium-voltage-power-distribution-control-systems/vacclad-w-38-kv-42-wide-metal-clad-medium-voltage-switchgear.html) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [dcRow](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory)

## 03 · 무정전 전원

### [800 V DC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3)

중압 교류 → 중앙 변환 장치 → 800 V DC 모선

여러 랙이 공유하는 중앙 정류기가 교류를 직류로 바꿉니다. 배터리는 직류 모선에 연결해 전력이 부족한 순간을 메웁니다. 480V AC를 선택하면 UPS의 정전 전환을 볼 수 있습니다.

NVIDIA가 공개한 차세대 중앙 변환안을 참고한 모형입니다. 전력센터에서 교류를 직류로 바꿔 랙까지 공급합니다. 전환기에는 랙 옆 별도 전력장치에서 정류하는 방식도 있습니다. 기존 UPS의 역할은 480V AC 보기에서 비교할 수 있습니다.

800V 중앙 정류안 · 변압기에서 교류 전압을 낮추고, 정류기에서 800V 직류로 바꾸는 개념도입니다. 몰드 변압기와 전시 모듈의 형태를 참고했습니다. 장비 비율, 대수와 배선은 설명용입니다. 랙 옆에서 정류하는 시연은 별도 보기에서 확인할 수 있습니다.

[전력 보충](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&detail=1) · 필요한 전력이 갑자기 늘거나 입력이 끊어지면 저장장치가 변환기를 통해 직류 모선에 전력을 보탭니다. 저장 시간은 용량과 부하에 따라 달라집니다.

[실증 사례](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&detail=2) · SuperLab에서는 옆 랙의 전력 장치인 사이드카에 415~480V 교류를 넣어 800V 직류를 만들었습니다. 여기서는 변환 장소가 중앙 전력센터에서 랙 옆으로 바뀝니다. SuperLab에서 시연한 415~480V AC 입력과 800V DC 출력을 분리해 표현했습니다. 사진에서 보이는 검은 배선과 타공판을 참고했습니다. 나란히 놓인 랙 후면은 DGX 배열에 변환 선반을 넣은 가정입니다. 모듈 수·선반·배선 경로는 설명용입니다.

[전력 랙](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&detail=3) · Vertiv PowerDirect 5000의 예비 사양입니다. 30kW 모듈을 여섯 개씩 다섯 선반에 채우면 합계는 900kW입니다. 이 중 100kW는 예비 용량이고, 배전 정격은 800kW입니다. Vertiv PowerDirect 5000 예비 사양서의 외곽 치수와 전후면을 참고했습니다. 전원 모듈과 저장 모듈의 위치는 사진에 따른 추정이고 후면 배선과 화면은 설명용입니다. SuperLab의 장비와 동일한 제품으로 확인되지 않았습니다. 사업비에는 추가하지 않았습니다.

[후면](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&detail=4) · 뒤쪽에는 전력 분배부와 배선이 모입니다. 같은 랙에 배터리와 커패시터를 구성할 수 있습니다. 배터리는 정전 때 전력을 공급하고 커패시터는 짧은 부하 변동을 흡수합니다. Vertiv PowerDirect 5000 예비 사양서의 외곽 치수와 전후면을 참고했습니다. 전원 모듈과 저장 모듈의 위치는 사진에 따른 추정이고 후면 배선과 화면은 설명용입니다. SuperLab의 장비와 동일한 제품으로 확인되지 않았습니다. 사업비에는 추가하지 않았습니다.

### [480 V AC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&power=ac)

상용 전원 → 자동 절체기 → UPS → 열별 배전반

평소엔 전력망에서 받은 교류를 UPS가 직류로 바꾼 뒤 다시 일정한 480V 교류로 만들어 서버에 보냅니다. 배터리는 충전 상태로 대기합니다.

무정전 전원장치(UPS)는 전원에 문제가 생겨도 부하에 계속 전력을 공급합니다. 자동 절체기(ATS)는 두 입력 중 어느 쪽을 쓸지 선택합니다. 여기서는 온라인 이중 변환 방식의 동작을 전력 경로 하나로 확대했습니다.

교류 계통도 · UPS실 사진과 발전기 외관을 참고했습니다. 실내 배전반과 별도 공간의 발전기를 한 화면에 모았습니다. 배터리 덮개를 열고 연결 순서를 강조했습니다.

[정전 직후](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&power=ac&detail=1) · 상용 입력이 끊기면 배터리가 UPS 내부 직류 회로에 전기를 공급합니다. 인버터는 계속 480V 교류를 만듭니다. 이 설계는 정격 부하에서 5분을 확보합니다.

[발전기 가동](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&power=ac&detail=2) · 발전기의 전압과 주파수가 안정되면 자동 절체기(ATS)가 UPS 입력을 발전기로 바꿉니다. 부하를 넘겨받은 뒤에는 배터리를 다시 충전할 수 있습니다.

[UPS 외관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&power=ac&detail=3) · Schneider Electric Galaxy VX의 1,250kW 구성입니다. 왼쪽 입출력반 한 대 옆에 전력 변환반 다섯 대가 붙습니다. 배터리는 이 캐비닛 밖에 둡니다. 480V Galaxy VX의 GVX1250K1250NGS 구성을 참고했습니다. 외곽 치수와 캐비닛 수는 사양서, 문과 팬의 배치는 설치 문서에 근거합니다. 내부 배선, 표시 화면과 개방 각도는 예시이며 정비 지침이 아닙니다. 사업비에는 추가하지 않았습니다.

[UPS 내부](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=3&power=ac&detail=4) · 입출력반에는 제어 화면과 정지형 스위치가 있습니다. 오른쪽 다섯 캐비닛에서 교류를 직류로 바꿨다가 다시 480V 교류로 만듭니다. 정전 시 배터리가 직류 회로에 전기를 댑니다. 480V Galaxy VX의 GVX1250K1250NGS 구성을 참고했습니다. 외곽 치수와 캐비닛 수는 사양서, 문과 팬의 배치는 설치 문서에 근거합니다. 내부 배선, 표시 화면과 개방 각도는 예시이며 정비 지침이 아닙니다. 사업비에는 추가하지 않았습니다.

**800 V DC · 전력센터 → 800 V DC 모선**  
공개 자료 · 변압기는 교류의 전압을 바꾸고, 정류기는 전류가 한 방향으로 흐르도록 교류를 직류로 바꿉니다. NVIDIA는 이 기능을 전력센터에 모아 800V 직류로 보내는 안을 제시했습니다. Visionbay의 K-1 계획에는 Vertiv가 전력·냉각 기술로 참여합니다. [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/)

**800 V DC · 에너지 저장장치 → 800 V DC 모선**  
설계 가정 · 배터리와 전력 변환기를 직류 모선에 연결해 부하가 급증하거나 전원 공급이 줄어들 때 에너지를 보충하는 예입니다. 저장 용량과 예비 발전 방식은 별도 설계 항목입니다. AC 사례의 UPS 5분을 그대로 적용하지 않습니다. [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/)

**800 V DC 사이드카 · 415~480 V AC → 전력 사이드카**  
공개 자료 · 기존 시설의 교류 배전을 유지하고 옆 랙에서 800V 직류로 변환하는 방식도 있습니다. 중앙 정류 방식과는 서로 다른 구성입니다. [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase)

**800 V DC 사이드카 · 전력 사이드카 → 랙 직류 입력**  
공개 자료 · SuperLab의 시연과 Delta의 전시 제품은 별개 사례입니다. Delta가 공개한 MGX용 1U 변환 선반은 입력 800V를 직류 50V로 바꿉니다. 이 수치를 모든 NVL72에 적용할 수는 없습니다. [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase)

**480 V AC · ATS → UPS 정류기**  
공개 자료 · 자동 절체기(ATS)가 정상인 상용 전원을 선택합니다. 5,000A 주배전반을 거쳐 UPS 안의 정류기가 교류를 직류로 바꿉니다. 이 전류로 인버터를 돌리고 배터리도 충전합니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html)

**480 V AC · UPS 정류기 → 직류 회로**  
공개 자료 · 직류 회로를 가운데 두면 입력 전압과 주파수가 흔들려도 인버터가 출력 파형을 새로 만들 수 있습니다. 전원이 사라질 때도 배터리가 같은 직류 회로를 받쳐 줍니다. [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html)

**480 V AC · 배터리 → 직류 회로**  
공개 자료 · 발전기는 기동할 시간이 필요합니다. 그동안 배터리가 인버터를 계속 가동합니다. 설계서의 5분은 정격 부하에서의 저장 시간입니다. 실제 지속 시간은 부하와 배터리 상태에 따라 달라집니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html)

**480 V AC · 비상 발전기 → ATS**  
공개 자료 · 전압과 주파수가 허용 범위에 들어오면 ATS가 발전기 입력을 선택합니다. 발전기가 UPS와 부하에 전기를 공급합니다. 전력망이 복구되면 안정 상태를 확인하고 상용 입력으로 돌아옵니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [generator](https://www.eaton.com/de/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/six-considerations-to-achieving-generator-ups-harmony.html)

**480 V AC · 직류 회로 → UPS 인버터**  
공개 자료 · 정류기와 반대 방향의 변환입니다. 정상·정전·발전기 운전 중 어느 상태에서도 인버터 아래쪽 장비는 동일한 규격의 출력을 받습니다. 그림은 이중 변환 경로를 보여 주며 정비용 우회 회로는 생략했습니다. [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html) [generator](https://www.eaton.com/de/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/six-considerations-to-achieving-generator-ups-harmony.html)

**480 V AC · UPS 인버터 → 열별 배전반**  
공개 자료 · 설계 113은 한 경로에 UPS 1,250kW 세 대를 병렬로 두고, 홀마다 A~D 네 경로로 나눕니다. Max-Q 56랙에는 네 경로를 모두 씁니다. 한 경로를 쉬게 하면 설계서의 Max-Q 가동 예시는 최대 50랙입니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2)

확인할 점 · 설계 113은 홀마다 1,250kW UPS 세 대를 네 경로에 둡니다. 홀당 12대 15MW로, 이 모형의 홀당 IT 부하 11.0MW의 1.36배입니다. 한 경로를 쉬면 가동 랙이 56대에서 50대로 줄어듭니다. 800V 중앙 정류로 가면 이 자리가 정류기와 배터리 랙으로 바뀝니다.

관련 기업 코드 · 267260, 010120, ETN, SU.PA, VRT, 2308

근거 · [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [ups](https://www.eaton.com/gb/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/choosing-the-optimal-ups-topology-.html) [generator](https://www.eaton.com/de/en-gb/products/backup-power-ups-surge-it-power-distribution/backup-power-ups/six-considerations-to-achieving-generator-ups-harmony.html) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [windings](https://assets.siemens-energy.com/dam/ed013c5e-da8b-43b4-a553-b05800968d44/GEAFOL-CARECO-operational-manual-updated-pdf_Original%20file.pdf#page=8) [batteryModule](https://www.productinfo.schneider-electric.com/galaxyliion/990-6460-galaxy-lithium-ion-battery-cabinet-receiving-and-unpacking/English/990-6460C_EN.pdf#page=2) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [modulePhoto](https://www.se.com/rs/sr/product/LIBSESMG16IEC/galaxy-lithiumion-battery-cabinet-iec-with-16-x-2-04-kwh-battery-modules/) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [directInfo](https://assets.vertiv.com/adaptivemedia/rendition?id=9dc0fb99c8db61e8f15e4efc860eb804fcb07e87) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [upsRoom](https://baxtel.com/data-center/equinix-secaucus-ny2-ny4-ny5-ny6) [cabinetPhoto](https://www.se.com/us/en/product/GVXP250KD/galaxy-vx-250kva-400-480v-power-cabinet/) [atsPhoto](https://partsforus.com/products/new-1200-amp-asco-300-series-h03ausb30800cgxm-automatic-transfer-switch) [diesel](https://www.zeppelin-cat.no/no/power/produkter/electric-power-generation/dieselgenerator/cat-c175-20-60-hz) [dieselSpec](https://emc.cat.com/n/api/pubdirect?media_string_id=TSS-DM8265-04-GS-EPG-11266895.pdf#page=1) [upsDimensions](https://www.productinfo.schneider-electric.com/galaxyvx_iec/5ac76feb46e0fb00011d4e36/990-5850E%20400%20V%20Technical%20Specifications/English/990-5850L_EN.pdf#page=53) [vxSpec](https://productinfo.se.com/galaxyvx_ul/5968bd3b46e0fb0001f24e08/990-5451E%20Technical%20Specifications%20480%20V/English/990-5451L_EN.pdf#page=61) [vxFront](https://download.se.com/files?p_Doc_Ref=990-6264_EN&p_File_Name=990-6264J_EN.pdf&p_enDocType=User+guide#page=52) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/) [dcRow](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory)

## 04 · 전산실

### [800 V DC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4)

800 V DC 버스웨이 → 4회로 → 랙 변환 선반 4개

전력센터에서 온 800V 직류는 통로 위 천장 버스웨이를 지나고, 랙마다 4개 분기 회로로 나뉩니다. 가는 광케이블은 따로 정리하고, 공급·회수 배관은 랙 뒤로 내려갑니다.

NVIDIA 백서의 125A 분기 한 회로는 800V에서 계산상 100kW입니다. 188kW를 쓰는 랙에는 한 회로로 부족합니다. 이 모형에서는 랙마다 분기 4개가 서로 다른 DC/DC 선반을 공급합니다. 188kW를 균등하게 나누면 변환 손실을 제외하고 회로당 47kW, 약 59A입니다. 분기 수는 가정이며 상위 전원의 이중화는 생략했습니다.

800V 배전 예시 · 실제 전산실의 상부 배관과 CoreWeave의 Vera Rubin 전면 케이블을 참고했습니다. 긴 통로는 배선 경로를 보이기 위해 랙을 한 줄에 26대씩 이어 붙인 별도 예시입니다. 건물 평면도에서는 연산 랙을 네 줄로 나눕니다. 배선 색과 케이블 수는 가정입니다. 사진에서 800V 배전 여부를 판정할 수 없어 천장 버스웨이와 분기함은 NVIDIA 800 VDC 백서의 열 단위 중앙 정류안을 따라 그렸습니다. 125A 분기 한 회로는 800V에서 계산상 100kW입니다. 랙마다 4회로로 부하를 나누는 구성은 가정입니다. 버스웨이 구간별 급전 및 예비 전원은 생략했습니다.

[랙 전면](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&detail=1) · 커넥터를 나온 가는 광점퍼는 둥글게 휘어 랙 양옆의 정리대를 지나갑니다. 커넥터 바로 뒤를 꺾지 않고 장비를 꺼낼 때 쓸 여유 길이를 둡니다.

[천장 설비](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&detail=2) · 회색 버스웨이 아래 분기함에서 랙으로 전력이 내려갑니다. 이 예시에서는 125A 분기 4개가 랙 한 대의 변환 선반 4개에 각각 연결됩니다. 188kW를 균등 분담하면 회로당 47kW, 약 59A입니다. 변환 손실은 제외했습니다.

[냉각 배관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&detail=3) · 파란 띠를 두른 공급관에서 랙별 분기관이 갈라집니다. 랙에서 열을 받은 냉각수는 빨간 띠의 회수관으로 모입니다. 배관의 무게는 천장에 매단 행거가 받칩니다.

[분기 예비 용량](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&detail=4) · D4가 멈추고 나머지 세 선반이 188kW를 균등하게 나눠 맡는 가정입니다. 각 선반이 약 63kW를 내고, 800V 회로에는 손실을 제외하면 약 78A가 흐릅니다. 공통 버스웨이가 정전되면 네 회로 모두 영향을 받습니다. 한 분기가 멈춘 뒤 세 선반이 전력을 나눠 공급할 수 있다고 가정했습니다. 세 선반의 정격 합계는 270kW입니다. 실제 장비의 장애 전환이나 상위 전원 이중화를 검증한 결과는 아닙니다.

### [480 V AC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&power=ac)

전산실 510㎡ · 연산 랙 54대 · 통신 랙 32대

랙 전면의 가는 광케이블은 위쪽 선반에 모입니다. 굵은 전력 케이블은 다른 경로를 타고, 한 쌍의 냉각 배관은 랙 뒤로 내려갑니다.

한쪽에는 정비 공간을, 다른 쪽에는 공기가 흐를 통로를 둡니다. 천장 트레이와 배관은 장비를 꺼낼 때 간섭하지 않아야 합니다. 실제 공사에서는 전력·기계 설비 발주와 건물 시공이 겹쳐 진행됩니다.

전산실 예시 · 실제 전산실의 상부 배관과 CoreWeave의 Vera Rubin 전면 케이블을 참고했습니다. 긴 통로는 배선 경로를 보이기 위해 랙을 한 줄에 26대씩 이어 붙인 별도 예시입니다. 건물 평면도에서는 연산 랙을 네 줄로 나눕니다. 배선 색과 케이블 수는 가정입니다.

[랙 전면](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&power=ac&detail=1) · 커넥터를 나온 가는 광점퍼는 둥글게 휘어 랙 양옆의 정리대를 지나갑니다. 커넥터 바로 뒤를 꺾지 않고 장비를 꺼낼 때 쓸 여유 길이를 둡니다.

[천장 설비](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&power=ac&detail=2) · 사다리 모양 트레이에 통신선을 올리고 전력선은 분리해 지지합니다. 금속 배관의 파란 띠는 공급, 빨간 띠는 회수입니다. 각 랙에서 두 갈래가 한 쌍을 이룹니다.

[냉각 배관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=4&power=ac&detail=3) · 파란 띠를 두른 공급관에서 랙별 분기관이 갈라집니다. 랙에서 열을 받은 냉각수는 빨간 띠의 회수관으로 모입니다. 배관의 무게는 천장에 매단 행거가 받칩니다.

**800 V DC · 800 V DC 모선 → 랙 직류 입력**  
공개 자료 · 전력센터에서 직류로 바꿨으므로 랙마다 같은 교류 정류 과정을 반복할 필요가 줄어듭니다. 배전 장치와 보호기기도 직류에 맞춰야 합니다. 직류가 흐르는 구간과 변환 장치 위치는 구축 방식에 따라 다릅니다. [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/)

**480 V AC · 열별 배전반 → 전원 선반**  
계산 · 랙 열의 원격 배전반(RPP)이 회로별로 나눠 보냅니다. A~D 배전반에서 100A 회로가 두 개씩 들어옵니다. 100A는 각 회로의 정격이며 항상 그만큼 흐르는 것은 아닙니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

**광모듈 → 광트레이**  
해설 · 광섬유가 심하게 꺾이면 신호 손실이 커집니다. 전면에서 옆 정리대로 여유를 두고 올려서 상부 트레이를 통해 통신 랙으로 보냅니다. 화면의 색과 배선 위치는 구분을 위한 예시입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**랙 배기 → 팬월**  
공개 자료 · 설계 113은 수랭 랙 발열의 96%를 액체로, 나머지를 공기로 처리합니다. 랙 뒤의 더운 공기를 별도 통로와 천장으로 모아 대형 송풍 장치인 팬월로 되돌립니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

확인할 점 · 랙 한 대가 Max-Q에서 188kW, Max-P에서 227kW를 씁니다. 같은 홀 전력을 Max-P로 쓰면 54대가 44대로 줄어듭니다. 준공 면적이 아니라 랙당 허용 전력과 냉각 용량이 GPU 수를 정합니다.

관련 기업 코드 · DLR, SKA B

근거 · [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [dcRow](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory) [ethernetRA](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-hardware) [dgxNetwork](https://docs.nvidia.com/dgx/dgxvr-user-guide/networking.html) [corePhoto](https://www.coreweave.com/news/coreweave-delivers-nvidia-vera-rubin-nvl72-performance-at-production-scale-starting-with-cognition) [aislePhoto](https://www.ajc.com/business/2025/11/microsofts-newest-ai-superfactory-opens-at-sprawling-fayetteville-campus/) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase)

## 05 · 액체 냉각

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5)

콜드플레이트 → CDU → 시설 냉각수 → 외기

오른쪽 랙에서 나온 열은 가운데 냉각수 분배 장치(CDU)를 거쳐 왼쪽 냉각기로 갑니다. CDU 안에서 두 액체는 섞이지 않고 열만 건너갑니다.

설계 113에서 서버 냉각액은 랙에 45°C로 들어가 55°C로 돌아옵니다. CDU 안에서 열을 넘겨받은 시설 냉각수는 40°C에서 50°C가 되고 실외 냉각기에서 식습니다. 두 액체는 섞이지 않습니다. 수랭 랙 열의 4%와 공랭 통신 장비의 열은 별도 팬월과 칠러가 처리합니다.

냉각 계통도 · 실외 냉각기, CDU와 랙 일부를 서로 다른 배율로 배치했습니다. Vertiv XDU1350B 도면의 서버 측 병렬 펌프 세 갈래, Boyd 전시품의 하부 펌프 배치를 참고했습니다. 열교환기는 두 회로를 설명하기 위한 가스켓·볼트형 예시이며 실제 XDU의 브레이징 구조와 다릅니다. 배관색은 상대 온도이며 계기 지시는 예시입니다.

[CDU](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5&detail=1) · 랙에서 55°C로 돌아온 액체가 가운데 금속판에 열을 내주고 45°C로 식습니다. 아래 펌프가 이 액체를 다시 랙으로 밀어 보냅니다.

[랙 배관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5&detail=2) · 파란 공급관이 45°C 냉각액을 각 트레이에 나눠 보냅니다. 칩 위 금속 냉각판에서 열을 받은 액체는 주황색 회수관에 모여 55°C로 CDU에 돌아갑니다.

[전열판](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5&detail=3) · 주황색은 서버에서 온 액체, 파란색은 시설에서 온 액체입니다. 두 액체가 금속판 양쪽을 반대 방향으로 지나갑니다. 검은 가스켓이 둘을 갈라놓고 얇은 판이 열을 전달합니다. Danfoss 그림 5의 유로와 Alfa Laval의 프레스 형상을 참고했습니다. 실제 Vertiv XDU의 브레이징 방식과는 다릅니다. 프레임을 생략하고 판의 두께와 간격을 늘렸습니다. 선은 흐름의 방향을 표시하며 실제 입자의 속도나 궤적을 나타내지 않습니다.

[실외 냉각](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5&detail=4) · 팬이 코일 사이로 바람을 보내 50°C 냉각수를 식힙니다. 더울 때는 입구 패드에 물을 적셔 공기부터 식힙니다. 설계 113의 V형 냉각기 원리를 보여 주는 축약 모형입니다. 앞쪽 패드 일부를 생략해 코일을 드러냈습니다. 화살표는 공기 방향입니다. 도시별 전환점은 설계 사례이고 날씨는 가상입니다. 해수면 표준기압에서 Stull 식으로 습구온도를 근사하고 기온과 습구온도 차이의 80%만큼 공기가 식는다고 가정합니다. 제품 보증값이 아닙니다. 냉각수 온도는 코일 면적, 풍량과 부하에 따라 달라집니다.

[실내 공조](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=5&detail=5) · 수랭 랙의 열 중 4%와 공랭 통신 장비의 열은 실내 공기로 나갑니다. 오른쪽 팬월이 20°C 냉수로 공기를 식혀 약 26°C로 내보냅니다. 설계 113의 공조 회로를 설명하는 모형입니다. 실외 칠러와 축열 탱크, 실내 팬월을 다른 배율로 나란히 놓았습니다. 장비 길이와 팬 수를 줄이고 펌프·밸브·예비 장비 일부를 생략했습니다. 화살표는 팬월의 급기와 칠러의 배기 방향을 나타냅니다. 팬월의 그릴 일부를 걷어 팬을 드러냈습니다.

Schneider Electric 설계 113의 수랭 랙 한 대 기준. 기후·부하·기종에 따라 달라집니다.

- 서버 냉각액 · CDU 서버측 → 45°C → 콜드플레이트 → 55°C → CDU 서버측

- 시설 냉각수 · 실외 냉각기 → 40°C → CDU 시설측 → 50°C → 실외 냉각기

- 공조 냉수 · 칠러 → 20°C → 팬월 → 30°C → 칠러

실외 냉각의 날씨 실험은 패드 효율 80% 가정입니다. 패드를 통과해 코일로 들어가는 공기 온도 예시. 냉각수 출구 온도나 냉각 용량을 계산하지 않습니다.

**실외 냉각기 → CDU 시설측**  
공개 자료 · 실외 열교환기에 바람을 통과시켜 물과 글리콜 혼합액을 식힙니다. 설계 113에서 시설 쪽 공급 온도는 40°C입니다. 팬월에 공급하는 20°C 냉수는 별도 회로입니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**CDU 시설측 → 실외 냉각기**  
공개 자료 · 서버에서 넘어온 열을 받은 액체가 50°C로 돌아옵니다. 실외 냉각기가 이 열을 공기 중으로 방출하고 다시 보냅니다. 두 온도는 시설 설계값입니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**CDU 서버측 → 공급 매니폴드**  
공개 자료 · CDU의 펌프가 서버 쪽 액체를 순환시킵니다. 수직으로 선 분배관인 매니폴드가 여러 트레이에 나눠 보냅니다. 설계 113은 홀당 액체식 CDU 여덟 대 중 여섯 대가 필요합니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

**공급 매니폴드 → 콜드플레이트**  
공개 자료 · 후면 접속구와 내부 분배관을 거친 액체가 금속판 내부 통로를 지나갑니다. 칩에서 금속판으로 전도된 열을 액체가 흡수합니다. 칩 표면과 냉각액은 금속 벽으로 분리됩니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more)

**콜드플레이트 → 회수 매니폴드**  
공개 자료 · 각 트레이를 통과한 액체가 회수관으로 합쳐집니다. 빨간색과 파란색은 상대적인 온도 차이를 표현합니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**회수 매니폴드 → CDU 서버측**  
공개 자료 · 칩이 계속 전력을 쓰면 열도 계속 발생합니다. 별도의 설비용 UPS가 CDU와 펌프를 지탱하고 축열 탱크가 냉각 설비가 다시 기동할 때까지 5분간 냉각을 이어갑니다. [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**CDU 서버측 → CDU 시설측**  
공개 자료 · 열교환기에서는 금속판을 사이에 두고 열만 이동합니다. 서로 독립된 두 회로여서 시설 쪽 물과 서버 쪽 냉각액의 수질과 압력을 따로 관리할 수 있습니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [energy](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design_0.pdf)

**칠러 → 팬월**  
공개 자료 · 공조용 칠러는 별도 배관으로 팬월에 20°C 냉수를 보냅니다. 외기가 충분히 차면 프리쿨링으로 압축기 사용을 줄입니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [xca](https://download.se.com/files?p_Doc_Ref=XCA_Brochure_EN)

**팬월 → 칠러**  
공개 자료 · 팬월의 코일이 실내 공기에서 열을 받습니다. 30°C로 따뜻해진 냉수가 칠러로 돌아가고 약 26°C의 공기는 전산실로 나갑니다. [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [fanWall](https://download.se.com/files?p_Doc_Ref=FWCV_150-500kW_Brochure_EN)

확인할 점 · 설계 113은 홀당 CDU 여덟 대 중 여섯 대로 부하를 감당합니다. 발열의 96%가 액체로 나가므로 랙 한 대에서 약 180kW가 배관을 탑니다. 전체 용량이 충분해도 랙별 유량이 모자라면 칩이 속도를 낮추므로 CDU 대수보다 랙별 유량과 배관 압력 손실을 봅니다.

관련 기업 코드 · SU.PA, VRT, 066570

근거 · [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [pad](https://guntner.com/en-gb/products/accessories/hydroblu) [stull](https://journals.ametsoc.org/doi/full/10.1175/JAMC-D-11-0143.1) [fanWall](https://download.se.com/files?p_Doc_Ref=FWCV_150-500kW_Brochure_EN) [xca](https://download.se.com/files?p_Doc_Ref=XCA_Brochure_EN) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [facility](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=3) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [dryPhoto](https://ceflaengineering.com/insights/case-study/poste-italiane) [cduPhoto](https://www.vertiv.com/en-emea/products-catalog/thermal-management/high-density-solutions/liebert-xdu1350-coolant-distribution-unit/) [pumpPhoto](https://www.businesswire.com/news/home/20251010498843/en/Boyd-to-Showcase-Googles-Recently-Released-Two-Megawatt-Project-Deschutes-Coolant-Distribution-Unit-at-the-2025-Open-Compute-Project-OCP-Summit) [cduPlan](https://www.vertiv.com/4a1ac5/globalassets/shared/vertiv-liebert-xdu1350-coolant-distribution-unit_application-and-planning-guide_sl-71309.pdf#page=35) [cduDetail](https://www.vertiv.com/4ab10c/globalassets/shared/liebert-xdu1350-coolant-distribution-unit-installation-and-commissioning-guide-sl-70625.pdf#page=34) [plateFrame](https://www.alfalaval.com/en-gb/products/heat-transfer/plate-heat-exchangers/gasketed-plate-and-frame-heat-exchangers/) [dryPlan](https://www.evapco.com/sites/evapco.com/files/2026-05/EA26MRKT_AB_V2_WEB.pdf#page=7) [plateDrawing](https://assets.danfoss.com/documents/latest/614853/AQ356845617175en-010208.pdf#page=9) [platePhoto](https://www.alfalaval.com/globalassets/documents/local/united-states/heat-transfer/gasketed-plate-and-frame-heat-exchangers/alfa-laval---gphe-catalog-2022.pdf#page=6)

## 06 · 컴퓨팅 랙

### [800 V DC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6)

800 V DC → DC/DC 선반 → 54 V 버스바 → 보드 전압 조정기

같은 전력을 보낼 때 전압이 높으면 전류가 줄어듭니다. 이 가상 설계는 800V 직류를 랙까지 가져와 DC/DC 선반에서 54V로 낮추고, 랙 뒤 버스바로 트레이에 나눕니다. 실제 DGX 전원 선반은 480V AC 보기에서 확인할 수 있습니다.

Vera Rubin NVL72의 GPU 72개와 NVLink 구조에 NVIDIA의 800V 중앙 배전 개념을 적용했습니다. NVIDIA 백서는 가까운 세대가 랙 안 54V 배전을 그대로 쓴다고 적었습니다. 내부 변환기 위치와 수량은 설명을 위한 가정입니다. NVIDIA는 NVL72용 800V 배전 도입 시점을 2027년으로 제시했습니다.

800V 랙 가정 · 연산·스위치 배치는 DGX 구성도를 따릅니다. 800V DC/DC 선반은 백서의 54V 출력 예시를 적용한 가정입니다. 회로별로 선반 한 개에 인입하고 네 선반의 출력을 후면 중앙 버스바에 모읍니다. 선반 수와 배선 경로는 가정입니다. 480V AC 보기에 DGX 가이드의 3U 전원 선반을 표시합니다.

[후면 배관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&detail=1) · 랙 뒤 중앙의 수랭식 버스바 한 세트에 각 트레이의 전원 클립이 맞물립니다. 양옆에는 NVLink 카트리지, 가장자리에는 냉각수 공급관과 회수관이 있습니다.

[전압 변환](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&detail=2) · NVIDIA 백서의 초기 전환 예시는 15kW 모듈 6개로 800V를 54V로 낮춥니다. Delta가 전시한 50V 출력 선반과 구별해야 합니다. 이 모형은 800V 분기 4개가 선반 4개에 각각 연결되고 54V 출력이 중앙 버스바에 모이는 구성입니다. 선반 수는 가정입니다.

[트레이 인출](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&detail=3) · 트레이를 꺼내 윗덮개를 엽니다. 냉각수·전원·NVLink 접점은 트레이 뒤쪽에서 랙과 맞물립니다. 배선 분리와 작업대로 옮기는 과정은 생략한 설명용 동작입니다.

[버스바 접점](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&detail=4) · 랙 뒤 중앙에 세로로 고정된 버스바에 트레이 중앙의 클립이 맞물립니다. 한 세트 안에 절연된 공급 도체와 귀환 도체가 있습니다. 주변 카트리지와 외함을 걷어 낸 확대 모형입니다. Lenovo의 랙 구성과 트레이 후면도, NVIDIA의 상면도에서 중앙 버스바와 클립의 위치를 확인했습니다. 접촉편과 절연부의 모양, 수랭 구조와 움직이는 거리는 원리를 보여 주기 위한 예시입니다.

### [480 V AC](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&power=ac)

전원 선반 4개 → 54 V 버스바 → 연산 트레이 18개

교류 케이블 여덟 가닥이 전원 선반 네 개에 두 가닥씩 꽂힙니다. 선반이 만든 54V 직류가 뒤쪽 버스바를 타고 GPU 72개가 들어 있는 랙에 공급됩니다.

전원 선반 네 개가 직류를 수랭식 금속 도체인 버스바에 보냅니다. 최고 성능 모드(Max-P)는 랙당 227kW를 쓰므로 같은 전력 한도에서 가동할 수 있는 랙이 줄어듭니다. 후면에는 액체 공급·회수관과 NVLink 구리 배선이 함께 있습니다. 랙 배치 그림은 기능별로 단순화했습니다.

DGX 배치 · 공개된 DGX 랙은 위부터 관리 스위치 2대, 전원 선반 2개, 연산 트레이 10장, 스위치 트레이 9장, 연산 트레이 8장, 전원 선반 2개 순입니다. 전면 광점퍼의 경로는 가정이며 후면은 덮개 안쪽을 보였습니다. 인출 장면은 유지보수 방법을 설명하지 않습니다.

[후면 배관](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&power=ac&detail=1) · 가장자리의 공급·회수 매니폴드가 각 트레이와 연결됩니다. 랙 뒤 정중앙의 수랭식 버스바가 54V 직류를 공급하고, 그 양옆의 구리 케이블 카트리지는 NVLink 신호를 나릅니다.

[전원 선반](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&power=ac&detail=2) · 한 선반에는 전원공급장치가 6개 있습니다. 110kW는 선반의 정격입니다. 예비 용량이 있어 선반 네 개의 정격을 더한 값과 랙의 운전 전력은 다릅니다.

[트레이 인출](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&power=ac&detail=3) · 트레이를 꺼내 윗덮개를 엽니다. 냉각수·전원·NVLink 접점은 트레이 뒤쪽에서 랙과 맞물립니다. 배선 분리와 작업대로 옮기는 과정은 생략한 설명용 동작입니다.

[버스바 접점](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=6&power=ac&detail=4) · 랙 뒤 중앙에 세로로 고정된 버스바에 트레이 중앙의 클립이 맞물립니다. 한 세트 안에 절연된 공급 도체와 귀환 도체가 있습니다. 주변 카트리지와 외함을 걷어 낸 확대 모형입니다. Lenovo의 랙 구성과 트레이 후면도, NVIDIA의 상면도에서 중앙 버스바와 클립의 위치를 확인했습니다. 접촉편과 절연부의 모양, 수랭 구조와 움직이는 거리는 원리를 보여 주기 위한 예시입니다.

**800 V DC · 랙 직류 입력 → DC/DC 변환기**  
계산 · 비교를 위해 188kW 전부를 같은 전압으로 보낸다고 놓습니다. 변환 손실을 제외하면 800V에서는 235A, 54V에서는 약 3,481A입니다. 실제로는 여러 회로에 나뉩니다. 같은 거리와 저항일 때 전류가 낮으면 도체의 발열도 줄어듭니다. [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2)

**800 V DC · DC/DC 변환기 → 연산 트레이**  
해설 · 보드 가까이에서 직류 전압을 낮추고 전압 조정기가 칩에 맞춰 다시 조절합니다. NVIDIA는 차세대 구조에 12V 중간 단계를 예로 들었습니다. Vera Rubin NVL72의 모든 제품에 같은 내부 전압이나 배치가 적용된다는 뜻은 아닙니다. [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/)

**480 V AC · 전원 선반 → 직류 버스바**  
공개 자료 · DGX 전원 선반의 입력 범위는 415~480V 교류입니다. 한 선반 안에 18.3kW 전원 모듈 여섯 개가 있습니다. 네 선반은 3+1 구성으로 예비 용량까지 포함합니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4)

**480 V AC · 직류 버스바 → 연산 트레이**  
공개 자료 · 낮은 전압으로 큰 전력을 전달하려면 전류가 커집니다. 수랭식 금속 도체인 버스바가 트레이들로 54V를 분배합니다. 보드 안에서는 칩에 맞게 전압을 더 낮춥니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

확인할 점 · 랙 한 대 750만 달러 가정에서 486대가 36.45억 달러, 투자비의 61.6%입니다. 서버 조립 기업의 랙 판매액에는 GPU와 메모리 값이 이미 들어 있어, 부품 공급사의 매출을 여기에 더하면 같은 지출을 두 번 셉니다.

관련 기업 코드 · 2308, DELL, SMCI, 2317, NVDA

근거 · [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [vrClip](https://lenovopress.lenovo.com/lp2527-lenovo-nvidia-vera-rubin-nvl72#figure-rear-view-of-the-compute-tray) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [epoch](https://epoch.ai/data/ai-chip-sales-documentation/methodology) [cdu](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=4) [trayLid](https://docs.nvidia.com/dgx/dgxvr-service-manual/compute-battery-replacement.html) [ethernetRA](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-hardware) [dgxNetwork](https://docs.nvidia.com/dgx/dgxvr-user-guide/networking.html) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [delta](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/) [corePhoto](https://www.coreweave.com/news/coreweave-delivers-nvidia-vera-rubin-nvl72-performance-at-production-scale-starting-with-cognition) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [k1](https://blogs.nvidia.com/blog/ocp-global-summit-vera-rubin-scale-ai-factories/) [dcRow](https://blogs.nvidia.com/blog/800-vdc-power-architecture-ai-factory)

## 07 · 연산 트레이

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7)

CPU ↔ NVLink-C2C ↔ GPU ↔ HBM4

길쭉한 1U 섀시의 앞쪽은 네트워크·저장장치, 뒤쪽은 연산 보드 두 장입니다. 검은 냉각판 아래의 칩은 ‘칩 배치’에서 볼 수 있습니다.

Vera Rubin 슈퍼칩 하나는 Vera CPU 한 개와 Rubin GPU 두 개를 묶습니다. 트레이 한 장에 슈퍼칩 두 개가 있으므로 랙 전체는 CPU 36개와 GPU 72개입니다. 외부 연산망으로 가는 ConnectX-9 어댑터도 트레이에 달립니다.

실물 대조 모형 · SuperLab 분해 사진과 DGX 상면도·정면도를 대조했습니다. 윗덮개를 열어 두 보드와 냉각판을 보였습니다. 후면 중앙 전원 클립은 Lenovo 그림 4를 참고했습니다. 전원부 소자와 MLCC의 배치·수량은 예시입니다. 형상과 치수는 근사치이며 판 내부 유로와 커넥터 핀 배열은 단순화했습니다. 분리 동작은 층의 관계를 보여 주기 위한 것으로, 실제 정비 순서와 이동 경로는 검증되지 않았습니다.

[냉각판](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=1) · 검은 냉각판 아래에 CPU와 GPU가 있습니다. 뒤쪽 금속 접속구 두 개가 랙의 공급·회수관에 맞물립니다. ‘흐름’에서 옆 호스와 분배관의 방향을 확인하세요. 판 안의 미세 유로는 생략했습니다.

[칩 배치](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=2) · 냉각판을 들어 낸 모습입니다. 중앙 전원부를 사이에 두고 보드가 두 장 놓입니다. 각 보드 뒤쪽에 Rubin GPU 두 개, 그 앞에 Vera CPU 한 개와 SOCAMM 메모리 여덟 개가 있습니다.

[전면 포트](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=3) · 양옆은 연산망용 ConnectX-9과 캐시 SSD 자리입니다. 중앙에는 저장망을 맡는 BlueField-4와 관리 단자가 있습니다. 아래쪽 두 손잡이로 트레이를 고정합니다.

[후면 접점](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=4) · 양 끝의 원통형 접속구로 냉각수가 드나들고, 가운데 전원 클립은 랙 중앙의 54V 버스바에 맞물립니다. 그 사이에 촘촘한 NVLink 접점이 있고 랙 안의 구리 케이블 카트리지와 맞물립니다.

[외함](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=5) · 랙에 장착할 때는 연산 보드와 냉각판 위에 금속 덮개가 놓입니다. 덮개를 열면 양쪽 냉각판과 내부 분배관을 볼 수 있습니다. 주름과 체결부는 추정 형상입니다. DGX 정비 문서에서 윗덮개의 존재와 그 아래 Bay-C 모듈의 위치를 확인했습니다. 덮개 고정 방식은 추정입니다. 덮개의 윤곽·보강부와 명판, 나사 위치와 개수는 설명용으로 구성했습니다. 이 장면은 정비 지침으로 사용할 수 없습니다.

[보드 전원부](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=7&detail=6) · 검은 칩과 회색 인덕터가 함께 전압을 낮춰 GPU에 전류를 공급합니다. 작은 베이지색 MLCC는 GPU가 갑자기 더 많은 전류를 쓸 때 전압을 안정시킵니다. DGX 연산 보드 위에 일반적인 다상 강압 회로를 예시로 구성했습니다. 전력단과 인덕터, MLCC의 위치·크기·수량과 PCB 배선은 Rubin 실물에서 확인한 값이 아닙니다.

**후면 접속구 → 내부 분배관**  
공개 자료 · 뒤쪽 양 끝에 냉각수 입구와 출구가 있습니다. 내부 분배관은 연산부 외에도 네트워크와 저장 부품의 냉각판에 액체를 보냅니다. 이 트레이 자체에는 냉각 팬이 없습니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more)

**내부 분배관 → 콜드플레이트**  
해설 · 분해 사진에 보이는 사각 덮개와 주름진 U자관을 재현했습니다. 칩 배치 보기에서는 위치를 설명하기 위해 냉각 부품을 숨깁니다. 유체의 내부 분기 순서와 체결부 치수는 추정하지 않습니다. [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

**Vera CPU → Rubin GPU**  
공개 자료 · 슈퍼칩 안에서는 CPU와 GPU가 NVLink-C2C로 메모리에 접근합니다. 다른 트레이의 GPU와 소통할 때는 랙의 NVSwitch를 사용합니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)

**연산 트레이 → ConnectX-9**  
공개 자료 · 트레이에는 연산 보드가 두 장 있습니다. DGX 가이드는 InfiniBand용 I/O 카드 두 장으로 설명합니다. 이더넷 참조 설계는 트레이당 ConnectX-9 모듈 네 개와 BlueField-4 한 개를 사용합니다. DGX의 다른 네트워크 구성과 구분해야 합니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

확인할 점 · 감가상각을 넣은 비용으로 GPU 한 개가 한 시간에 3.36달러, 캠퍼스 전체가 약 11.7만 달러를 씁니다. 데이터 준비가 늦어 GPU가 기다리는 시간에도 같은 돈이 나갑니다. 서버 성능을 비교할 때 전처리 시간과 실제 GPU 이용률을 함께 봅니다.

관련 기업 코드 · DELL, SMCI, 2317, NVDA, 000660, MU

근거 · [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [vrClip](https://lenovopress.lenovo.com/lp2527-lenovo-nvidia-vera-rubin-nvl72#figure-rear-view-of-the-compute-tray) [trayLid](https://docs.nvidia.com/dgx/dgxvr-service-manual/compute-battery-replacement.html) [ifxVr](https://www.infineon.com/products/power/dc-dc-converters/integrated-power-stages) [mpsVr](https://media.monolithicpower.com/investor-relations/events/MPS_Investor_Overview_Q3_2026.pdf#page=18) [tdkCoil](https://product.tdk.com/en/techlibrary/applicationnote/howto_power-inductors.html) [deltaCoil](https://filecenter.deltaww.com/IR/download/annual_report/2024annual.pdf#page=158) [semAi](https://www.samsungsem.com/global/product/application/ai-server.do) [murataCap](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter03-p3) [tdkCap](https://product.tdk.com/en/techlibrary/applicationnote/mlcc-solution-for-data-center-psu.html) [isuBoard](https://www.petasys.com/kor/product/server.jsp) [ttmBoard](https://www.ttm.com/en/markets-we-serve/computing/capabilities)

## 08 · GPU와 HBM4

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=8)

패키지 기판 → 인터포저 → GPU 다이 ↔ HBM4

실물에선 금속 덮개 아래에 숨은 GPU 다이 두 개와 HBM4를 펼쳤습니다. GPU 한 개에 HBM4 288GB, 랙 한 대에 20,736GB가 들어갑니다.

Rubin GPU는 두 개의 실리콘 다이와 HBM4 288GB를 탑재합니다. NVL72 제품표의 GPU 메모리 대역폭은 19.2TB/s입니다. NVIDIA의 별도 아키텍처 해설은 최대 22TB/s로 표기합니다. 그림은 패키징 원리를 보여주며 배선과 각 층의 두께는 설명을 위해 단순화했습니다.

패키지 분해도 · 전시 보드의 GPU는 금속 덮개로 가려집니다. 이 그림은 덮개 아래를 설명한 모형으로 다이 표면 무늬, 두께와 배선은 설명용입니다. 36GB·12단 제품 8개로 288GB를 표현했습니다. 금속 덮개는 샘플 외형을 참고했고 MLCC 배치와 전극 수, 분해 동작은 예시입니다.

[HBM4 12단](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=8&detail=1) · 한 묶음의 베이스 다이 위에 DRAM 12장이 쌓입니다. 실리콘을 관통하는 전극(TSV)과 층 사이의 미세 접점으로 데이터를 주고받습니다. 적층 간격과 표면 무늬는 확대 예시입니다.

[금속 덮개](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=8&detail=2) · 조립한 상태에서는 금속 덮개가 연산 다이와 HBM4를 가립니다. 공급된 냉각액은 이 덮개 위에 놓이는 콜드플레이트 안을 지나갑니다.

[MLCC 확대](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=8&detail=3) · 초록색 패키지 기판 가장자리에 MLCC가 줄지어 있습니다. 칩 가까이에 두면 전류가 오가는 경로가 짧아져 급격한 부하 변화에 대응하기 좋습니다. FC-BGA 패키지 기판의 가장자리와 아래쪽 납땜 볼을 확대했습니다. MLCC의 위치·규격·개수와 기판 층수는 설명용입니다. Rubin의 부품 명세와 개별 공급사는 추정하지 않습니다.

**HBM4 → Rubin GPU**  
계산 · NVL72 제품표에는 GPU당 HBM4 288GB, 대역폭 19.2TB/s로 나옵니다. 별도 아키텍처 해설에는 최대 22TB/s가 기재돼 있습니다. 72개의 용량 합은 랙당 20,736GB이고, 실제 모델 배치에는 작업 공간과 중복 데이터도 고려해야 합니다. [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [rubinArchitecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

**Rubin GPU → HBM4**  
공개 자료 · 실리콘 다이 두 개가 하나의 Rubin GPU 패키지를 이룹니다. 이 화면의 GPU 수는 패키지 수입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [pkg](https://www.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_WLSI)

확인할 점 · 이 캠퍼스 한 곳에 HBM4가 약 10PB(GPU 34,992개 × 288GB) 들어갑니다. 출하량은 칩 생산, HBM4 적층, 패키징 가운데 가장 느린 공정의 양품 비율을 따라가므로 세 공정의 증설과 고객 인증 일정을 나란히 봅니다.

관련 기업 코드 · NVDA, 000660, TSM, 009150, MU, 005930

근거 · [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [pkg](https://www.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_WLSI) [rubinArchitecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) [hbm12](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx) [chipSample](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-delivers-first-vera-rubin-ai-gpu-samples-to-customers-88-core-vera-cpu-paired-with-rubin-gpus-with-288-gb-of-hbm4-memory-apiece) [chipPhoto](https://www.tweaktown.com/news/110548/from-vera-rubin-to-pcie-gen-6-and-hbm4e-heres-some-of-the-tech-we-saw-at-nvidia-gtc-2026/index.html) [semAi](https://www.samsungsem.com/global/product/application/ai-server.do) [murataCap](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter03-p3) [tdkCap](https://product.tdk.com/en/techlibrary/applicationnote/mlcc-solution-for-data-center-psu.html) [semBga](https://www.samsungsem.com/global/product/substrate/package-substrate/fcbga.do) [ibidenFc](https://www.ibiden.com/ir/items/profile17_05.pdf) [shinkoFc](https://www.shinko.co.jp/english/product/docs/substrate_EN.pdf)

## 09 · 랙 내부망

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9)

GPU 01 → NVSwitch 18 → GPU 72

한 랙의 위쪽 10장과 아래쪽 8장은 GPU가 든 연산 트레이입니다. 두 구역 사이에 NVSwitch가 든 스위치 트레이 9장이 있습니다. 후면 구리 배선을 따라 신호가 이동합니다.

연산 트레이 18개에 GPU가 4개씩, 스위치 트레이 9개에 NVSwitch 칩이 4개씩 있습니다. 한 GPU는 스위치 칩 36개에 한 번씩 연결됩니다. 수동 구리 카트리지 네 개가 이 연결을 담당합니다. 실제로는 랙 한 대 안에서 중앙 스위치 9장 위에 연산 트레이 10장, 아래에 8장이 놓입니다. 랙 배치에서는 선택한 트레이와 신호 경로를 투시해 보여 줍니다. 논리도는 한 랙 안의 연결을 좌우로 펼친 그림입니다. 칩 번호와 세부 배선은 예시입니다.

단일 랙 투시도 · DGX Vera Rubin NVL72 한 대의 장착 순서를 따릅니다. 위에서부터 연산 트레이 10장, 스위치 트레이 9장, 연산 트레이 8장입니다. 색 띠는 선택한 트레이, 밝은 선은 해당 트레이와 후면 구리 배선을 지나는 신호입니다. 칩 번호, 카트리지 내부의 배선과 보드 위 경로는 설명용 예시입니다.

[GPU 논리도](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=1) · 한 랙을 좌우로 펼친 도식입니다. 선택한 GPU는 스위치 칩 36개에 링크를 하나씩 둡니다. 스위치 칩 하나에는 GPU 72개가 모두 연결됩니다. 선 하나는 논리 링크를 뜻합니다. 한 랙의 연산 트레이와 스위치 트레이를 좌우에 펼쳐 보였습니다. 2,592는 양방향 논리 링크 수입니다. 가운데 네 부품은 수동 케이블 카트리지입니다. 도식의 연결선과 칩 번호는 실제 케이블 수와 위치, 펌웨어 ID를 뜻하지 않습니다.

[전체 논리도](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=2) · 한 랙의 GPU 72개와 스위치 칩 36개를 좌우로 펼쳐 논리 링크 2,592개를 모두 표시했습니다. 각 링크는 양방향입니다. 여러 신호가 케이블과 커넥터로 묶입니다. 한 랙의 연산 트레이와 스위치 트레이를 좌우에 펼쳐 보였습니다. 2,592는 양방향 논리 링크 수입니다. 가운데 네 부품은 수동 케이블 카트리지입니다. 도식의 연결선과 칩 번호는 실제 케이블 수와 위치, 펌웨어 ID를 뜻하지 않습니다.

[트레이](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=3) · 랙 가운데 들어가는 스위치 트레이 한 장을 위에서 봅니다. 뒤쪽에 스위치 칩 네 개가 어긋나게 놓이고 양끝에 냉각수 접속구가 있습니다. 전면에는 관리부가 달립니다. DGX 공개 상면도에서 후면 접점, 칩 네 개의 배치, 냉각판과 호스, 관리부 배터리와 SSD 위치를 대조했습니다. 높이와 피팅, 내부 연결은 근사치입니다.

[냉각판](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=4) · 후면 양끝의 접속구부터 양옆의 굵은 호스를 따라가면 가로로 놓인 분배부에 닿습니다. 각 칩 위의 구리 냉각판에는 짧은 호스가 두 개씩 연결됩니다. 내부 유로는 생략했습니다. DGX 공개 상면도에서 후면 접점, 칩 네 개의 배치, 냉각판과 호스, 관리부 배터리와 SSD 위치를 대조했습니다. 높이와 피팅, 내부 연결은 근사치입니다.

[외함](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=5) · 스위치 트레이의 윗덮개는 앞쪽으로 밀어 고정하고 별 모양 홈이 있는 T6 나사로 조입니다. 덮개를 열면 네 개의 스위치 칩 위에 놓인 냉각판과 관리부가 보입니다. DGX 정비 문서의 T6 나사와 앞쪽으로 밀어 잠그는 동작을 반영했습니다. 덮개의 윤곽·보강부와 명판, 나사 위치와 개수는 설명용으로 구성했습니다. 이 장면은 정비 지침으로 사용할 수 없습니다.

[경로 논리도](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=9&detail=6) · 한 랙에 있는 GPU를 왼쪽에, NVSwitch를 오른쪽에 펼쳤습니다. 중앙의 네 개는 랙 뒤에 장착하는 수동 구리 케이블 카트리지입니다. 한 랙의 연산 트레이와 스위치 트레이를 좌우에 펼쳐 보였습니다. 2,592는 양방향 논리 링크 수입니다. 가운데 네 부품은 수동 케이블 카트리지입니다. 도식의 연결선과 칩 번호는 실제 케이블 수와 위치, 펌웨어 ID를 뜻하지 않습니다.

**송신 GPU → 구리 백플레인**  
공개 자료 · GPU가 만든 중간 결과가 트레이 뒤 커넥터로 나옵니다. 수동 구리 케이블 묶음이 이 커넥터와 스위치 트레이를 잇습니다. 광 변환을 거치지 않습니다. [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

**구리 백플레인 → NVSwitch**  
계산 · GPU 하나에 NVLink 6 링크 36개가 있고 각각 다른 스위치 칩에 닿습니다. 스위치 하나에는 GPU 72개가 하나씩 연결됩니다. 두 쪽에서 센 값은 같은 링크이므로 한 번만 셉니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

**NVSwitch → 수신 GPU**  
공개 자료 · 화면은 가능한 경로 하나입니다. 통신 작업은 여러 링크를 함께 쓸 수 있고, 216TB/s는 GPU별 양방향 정격 3TB/s를 72개에 걸쳐 합산한 값입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [nv6](https://www.nvidia.com/en-us/data-center/nvlink/)

확인할 점 · 랙 한 대에 NVLink 논리 연결 2,592개, 캠퍼스 전체로 약 126만 개가 구리로 이어집니다. 이 구간에는 광부품이 들어가지 않습니다. 랙 안 구리가 다음 세대에도 남는지가 구리 연결 부품과 광부품의 몫을 가릅니다.

관련 기업 코드 · SMCI, NVDA, APH

근거 · [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html) [nv6](https://www.nvidia.com/en-us/data-center/nvlink/) [nvDomain](https://docs.nvidia.com/dccpu/vera-mn-perf-tuning-guide/system.html) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [switchLid](https://docs.nvidia.com/dgx/dgxvr-service-manual/switch-battery-replacement.html)

## 10 · 랙 간 통신

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=10)

ConnectX-9 → 리프 → 스파인 → 다른 랙

랙 밖의 GPU로 갈 때는 이더넷 연산망을 탑니다. 노란색 A망과 청록색 B망은 별도의 리프와 스파인을 거칩니다. GPU 하나가 각 망에 800Gb/s씩 연결됩니다.

예시 설계에서는 트레이당 ConnectX-9 모듈 4개가 Spectrum-X 이더넷에 접속합니다. 모듈 하나에 네트워크 어댑터 두 개가 들어가며 합산 속도는 1.6Tb/s입니다. 두 어댑터의 신호는 별도 소켓을 거쳐 독립된 두 망으로 갑니다. 두 랙이 같은 리프에 연결되어 있으면 스파인을 거치지 않습니다. 선은 대표 연결만 보여 줍니다.

통신 연결도 · 두 이더넷 망을 펼친 도식입니다. SN6600-LD 외형을 참고해 스위치 앞면을 확대했습니다. 두 망에 속한 리프와 스파인은 각자 연결됩니다. 랙 두 대를 선택하면 한 GPU의 광 연결을 강조합니다. 리프가 같으면 스파인을 거치지 않는 최단 경로 예시입니다. 실제 포트 번호와 링크 수, 부하 분산 정책을 재현하지 않습니다.

[SN6600-LD](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=10&detail=1) · 한 대 높이가 2U인 수랭 스위치입니다. 가로 438mm, 전면 레버와 냉각수 접속구까지 길이 900mm입니다. 64개 소켓에 800Gb/s 신호를 두 개씩 받습니다. SN6600-LD 본체는 438×88mm, 접속구와 레버를 포함한 깊이는 약 900mm입니다. 공식 사진의 4행 16열 소켓 및 관리부를 참고했습니다. 레일과 접점은 근사이며 설치 상태에 따라 채워진 소켓이 달라집니다.

[광모듈](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=10&detail=2) · OSFP 광모듈 하나에 MPO 연결구가 두 개 있습니다. 이 2×DR4 구성은 각 연결구로 800Gb/s를 보냅니다. 모듈을 빼면 케이지 안쪽의 접점이 보입니다. 이중 포트 OSFP의 외피는 NVIDIA RHS 치수도를 따랐습니다. 접점과 잠금부, 광케이블 굽힘, 분리 간격은 설명용이며 플러그 두 개가 모듈에 어떻게 연결되는지 보여 줍니다.

[트레이 연결](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=10&detail=3) · GPU 하나를 고르면 800Gb/s 광 연결 두 개가 보입니다. 두 연결은 서로 다른 OSFP 소켓을 거쳐 독립된 두 망으로 갑니다. 각 소켓은 이웃 GPU와 함께 씁니다. NVIDIA 이더넷 참조 설계의 그림 6을 DGX 전면도와 대조했습니다. 소켓 여덟 개 중 C1, C3, C5, C7 네 곳에만 2×800Gb/s 광모듈을 끼웁니다. 각 색은 선택한 GPU의 두 경로입니다. GPU와 MPO 번호는 해당 그림 안의 예시이며 케이블 경로와 색, 커넥터 세부 치수는 추정입니다.

**ConnectX-9 → 광모듈**  
계산 · 모듈당 800Gb/s 어댑터 두 개가 서로 다른 OSFP 포트를 통해 두 망에 나뉘어 연결됩니다. 1.6Tb/s × 72 ÷ 8 = 14.4TB/s는 랙 전체 연산망의 한 방향 이론값입니다. NVLink는 송수신을 합산합니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [ethernetRA](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-hardware) [dualPlane](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-physical-topologies)

**광트레이 → 리프 스위치**  
공개 자료 · 이 구간에서 광모듈이 들어갑니다. 가까운 포트는 구리로도 이을 수 있어 광모듈 수량은 GPU 수가 아니라 배치 거리가 정합니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [optic](https://www.goldmansachs.com/pdfs/insights/goldman-sachs-research/optical-networking-the-next-mega-trend-in-ai-infrastructure/report.pdf#page=9)

**리프 스위치 → 스파인 스위치**  
해설 · 같은 리프 아래의 목적지는 스파인을 거치지 않습니다. 스파인 단수와 포트 수가 스위치와 광모듈 수량을 정합니다. 도식은 연결 단계를 펼쳐 보인 예시입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

**스파인 스위치 → 다른 랙**  
해설 · 수신 랙까지의 전송 시간은 가장 느린 구간과 혼잡이 정합니다. 통신이 잦은 작업을 한 랙 안에 두려는 이유입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

확인할 점 · 예시 연산망의 한 방향 합계는 랙당 14.4TB/s입니다. 랙 안 NVLink 216TB/s는 송수신을 합친 값입니다. 외부망·저장은 5.10억 달러로 투자비의 8.6%입니다. 광모듈 수량은 GPU 수가 아니라 거리와 스위치 단수가 정하고, 통신 규격을 바꾸면 스위치와 어댑터의 공급사 구성이 달라집니다.

관련 기업 코드 · NVDA, 009150, ANET, AVGO, COHR, LITE

근거 · [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [safra](https://oespecialista.safra.com.br/wp-content/uploads/2026/04/PROSPECT-34881-1.pdf#page=14) [optic](https://www.goldmansachs.com/pdfs/insights/goldman-sachs-research/optical-networking-the-next-mega-trend-in-ai-infrastructure/report.pdf#page=9) [ethernetRA](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-hardware) [dualPlane](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/networking-physical-topologies) [sn6Spec](https://networking-docs.nvidia.com/sn6000hw/specifications) [twin](https://networking-docs.nvidia.com/sn6000hw/nvidia-interconnect-for-spectrum-6-based-ethernet-switches) [lab](https://www.tomshardware.com/tech-industry/artificial-intelligence/behind-the-scenes-at-nvidias-engineering-superlab-vera-rubin-nvl72-running-openai-workloads-800vdc-demonstrated-and-more) [sn6](https://networking-docs.nvidia.com/sn6000hw/introduction) [twinSpec](https://networking-docs.nvidia.com/mms4b10xmtro1600g/__attachments/a_b469dbdfddcad82dee52c4838ecb9d46cefaa123cb959e8b2680a94942336456/MMS4B10-XM%20TRO%201600Gbps%20OSFP%20Twin-Port%202xDR4%2C%202xMPO%20-APC-%201310nm%20SMF%20Transceiver%20-up%20to%20500m.pdf?cb=1b0c2e19419430a6922f9273d0e12805#page=12) [dgxNetwork](https://docs.nvidia.com/dgx/dgxvr-user-guide/networking.html)

## 11 · 스토리지

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=11)

SSD → 공유 스토리지 → 저장망 → 연산 노드

트레이마다 NVMe 네 개와 BlueField-4 한 개가 있습니다. 공유 스토리지는 GPU끼리 통신하는 연산망과 분리된 이더넷 저장망으로 연결됩니다.

트레이당 BlueField-4 DPU 하나가 데이터 이동과 저장장치 접근을 돕습니다. 긴 대화 문맥을 다시 쓰기 위해 CMX 같은 별도 저장 계층도 둘 수 있습니다. 이 설계에서는 GPU끼리 통신하는 연산망과 고성능 데이터를 읽고 쓰는 이더넷 기반 저장망을 구분합니다.

스토리지 예시 · NS224 전면 사진과 480 × 85 × 484mm 규격을 참고해 선반 3대와 수직 캐리어를 그렸습니다. 회전축과 인출 방향은 제조사 도면에 따릅니다. 내부·후면과 이동량은 근사이며 거래 관계나 특정 설비의 구성을 뜻하지 않습니다.

[SSD 캐리어](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=11&detail=1) · 전면 버튼을 누르면 아랫부분을 축으로 캠 손잡이가 열립니다. 캐리어를 당기면 SSD가 가이드 레일을 따라 나옵니다. 서버 안에서 캐시로 쓰는 E1.S SSD와 크기와 자리가 다릅니다.

**공유 스토리지 → BlueField-4**  
공개 자료 · BlueField-4는 저장과 통신 처리를 돕고 트레이의 NVMe 장치 네 개는 자주 읽는 데이터를 캐시합니다. 부팅용 SSD 한 개는 별도입니다. [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

**연산 트레이 → 공유 스토리지**  
해설 · 동기식 체크포인트 저장은 계산을 지연시킬 수 있습니다. 비동기 저장은 대기 시간을 줄이지만 저장망과 메모리 자원이 필요합니다. 저장 간격이 짧으면 장애 시 다시 할 계산은 줄어듭니다. [sw](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/summary) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [asyncSave](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html)

확인할 점 · 이 모형은 저장장치를 외부망과 한 항목(랙당 105만 달러)으로 묶어 따로 떼어 볼 금액 근거가 없습니다. 총용량보다 여러 노드가 동시에 읽고 쓸 때의 처리량과 체크포인트 저장 중 GPU 대기 시간을 봅니다. 긴 문맥을 내려 두는 저장 계층(CMX)은 추론 쪽에서 새로 생기는 수요입니다.

관련 기업 코드 · MU, 005930, NTAP

근거 · [sw](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/summary) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [safra](https://oespecialista.safra.com.br/wp-content/uploads/2026/04/PROSPECT-34881-1.pdf#page=14) [optic](https://www.goldmansachs.com/pdfs/insights/goldman-sachs-research/optical-networking-the-next-mega-trend-in-ai-infrastructure/report.pdf#page=9) [asyncSave](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html) [shelfSpec](https://www.netapp.com/data-storage/disk-shelves-storage-media/) [nsDrive](https://docs.netapp.com/us-en/ontap-systems/ns224/service-replace-drive.html) [ssdPhoto](https://expresscomputersystems.com/products/netapp-ns224-ns224-sed-3-8-24-n-c-24x-3-84tb-nvme-ssd-aes-256-x4011a) [emptyShelf](https://www.piospartslap.de/?a=28347&lang=eng) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

## 12 · 작업 배정

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=12)

작업 대기열 → 스케줄러 → GPU 묶음 → 학습

여덟 랙의 GPU 576개를 세 작업에 나눠 배정했습니다. 각 랙 위의 점 하나가 GPU 하나입니다. 같은 수의 GPU가 비어 있어도 어디에 모여 있는지에 따라 다음 작업의 시작 시점이 달라집니다.

화면은 요청이 대기열에서 GPU 묶음으로 가는 순서를 보인 도식입니다. 이 모형은 스케줄러 제품이나 배정 정책을 가정하지 않습니다. 가동률에 따른 단가는 투자비 창의 판매 가동률로 바꿔 볼 수 있습니다.

작업 배정 개념도 · 위쪽은 작업, 아래는 랙, 한 점은 GPU 한 개입니다. 연결선은 논리적인 배정 관계입니다. 빈자리 비교는 같은 랙 안에서 72개를 요구하는 가정으로, 구동 중인 작업을 옮기는 과정을 뜻하지 않습니다.

[빈자리 분산](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=12&detail=1) · 각 랙에 9개씩 총 72개가 비어 있습니다. 같은 NVLink 도메인 안에서 GPU 72개를 모두 써야 하는 작업은 대기합니다. 황금색 점이 빈자리입니다.

[한 랙 확보](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=12&detail=2) · 빈 GPU는 똑같이 72개입니다. 이번에는 모두 6번 랙에 모여 있어 한 도메인을 요청한 작업이 바로 시작할 수 있습니다. 두 화면은 서로 다른 배치의 예입니다.

**스케줄러 → 연산 트레이**  
해설 · GPU 72개가 여러 랙에 흩어져 있으면 한 랙 안에서 통신하려는 작업을 바로 시작하기 어렵습니다. 빈 GPU 수가 같아도 팔 수 있는 묶음 수는 다릅니다. [sw](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/summary) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

**연산 트레이 → 학습 모델**  
해설 · 여러 GPU가 나눠 계산한 결과를 모을 때 가장 늦은 GPU를 나머지가 기다립니다. 느린 링크 하나가 작업 전체의 GPU 시간을 깎습니다. [sw](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/summary) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

확인할 점 · 기본 가정에서 판매 가동률이 85%에서 70%로 떨어지면 GPU 한 개의 시간당 손익분기 단가가 3.95달러에서 4.79달러로 오릅니다. 순간적으로 비어 있는 GPU 비율은 연간 판매 가동률과 구분합니다.

관련 기업 코드 · CRWV, MSFT

근거 · [sw](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/summary) [parts](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware) [hardware](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html)

## 13 · 학습과 추론

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13)

질문 → 입력 처리 → 다음 토큰 예측 → 응답

학습은 예측과 정답을 비교해 모델 속 숫자인 가중치를 조정합니다. 추론은 그 값을 고정한 채 입력을 읽고 다음 토큰을 고릅니다.

3D 색판은 여러 층을 지나는 중간값을 나타냅니다. 판의 작은 네모는 수치 하나를 상징하며 색은 연산 단계를 구분합니다. 아래쪽은 각 층이 다시 읽는 키와 값입니다. 이 모형은 모델과 요청 구성, 토큰 처리량을 가정하지 않으므로 토큰당 원가는 계산하지 않았습니다. GPU 시간 기준의 비용은 투자비 창에 있습니다.

추론 개념도 · 입력과 출력 사이의 색판은 단계별 중간값을 나타냅니다. 작은 칸의 밝기와 크기, 연결선, 층수, 후보 점수는 임의입니다. 아래쪽은 KV 캐시의 논리적인 위치입니다. 실제 GPU 부품 배치와 토큰 분할을 재현하지 않습니다.

[입력 처리](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&detail=1) · 여러 입력 토큰을 함께 처리해 문맥을 계산합니다. 각 층의 키와 값은 나중에 재사용할 수 있게 KV 캐시에 남습니다. 이 계산으로 첫 응답 토큰의 확률도 얻습니다.

[다음 토큰](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&detail=2) · 방금 선택한 토큰과 캐시 속 문맥으로 다음 토큰을 예측합니다. 새 키와 값은 다시 캐시에 쌓입니다. 같은 과정을 종료 조건에 도달할 때까지 반복합니다.

한국의 수도는 서울이다. 교육용으로 나눈 토큰과 가상의 숫자입니다. 행렬·학습·생성은 각각 독립된 계산 예시입니다.

### [행렬 · Matrix multiplication](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=matrix)

입력 네 토큰을 각각 숫자 세 개로 표현했습니다. 입력 X의 한 행과 가중치 W의 한 열을 짝지어 곱하고 더하면 출력 Y의 한 칸이 됩니다.

파란색 X는 입력에 따라 달라지고, 주황색 W는 학습으로 정해집니다. 추론 중에는 같은 W를 여러 토큰에 적용합니다.

3D 색판은 중간값을 상징합니다. 여기서는 한 층의 선형 변환만 4×3과 3×2 행렬로 계산합니다. 편향과 비선형 연산은 생략했습니다.

Y = X W

{"X":[[1,2,0],[0,1,1],[2,0,1],[1,1,2]],"W":[[2,0],[1,-1],[0,2]],"Y":[[4,-2],[1,1],[4,2],[3,3]],"formula":"Y = X W"}

### [학습 · Training · Backpropagation](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=train)

학습 문장에서 “한국의 수도는” 다음의 정답은 “서울”입니다. 모델이 정답에 낮은 확률을 줬을 때 어떤 숫자를 바꿀지 따라가 보세요.

역전파는 손실에서 출발해 각 가중치가 손실에 미치는 영향인 기울기를 구합니다. 그다음 옵티마이저가 손실을 줄이는 방향으로 가중치를 바꿉니다.

다음 토큰 학습의 한 위치만 떼어 낸 두 후보 분류 예시입니다. 입력 1에 가중치 a와 b를 차례로 곱합니다. 서울의 점수는 a×b, 부산은 0입니다. 두 후보 점수에 소프트맥스를 적용해 정답 확률 p를 구합니다. 손실 L은 −ln(p)입니다. 학습률 1인 SGD를 한 번 적용합니다. 실제 학습은 보통 여러 위치와 문장의 손실을 함께 사용합니다.

입력 1에 a와 b를 곱합니다. 서울의 점수는 −0.400입니다. 두 점수를 확률로 바꾸면 서울은 40.1%입니다.

정답은 서울입니다. 정답 확률에 음의 자연로그를 취하면 손실은 0.913입니다. 정답 확률이 높을수록 손실은 작습니다.

정답 확률을 p라 하면 서울 점수에 대한 손실의 기울기는 p − 1 = −0.599입니다. 뒤에서부터 연쇄법칙을 적용하면 b의 기울기는 −0.599, a의 기울기는 0.239입니다. 아직 가중치는 그대로입니다.

두 가중치에서 각각 학습률 × 기울기를 뺍니다. 기울기가 양수인 a는 작아지고, 음수인 b는 커집니다.

같은 입력에 새 가중치를 적용하면 서울 확률은 53.8%, 손실은 0.620입니다. 일반적인 추론에서는 이 갱신을 하지 않습니다.

### [프리필 · Inference · Prefill](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=prefill)

추론할 때는 가중치를 고정합니다. 모델은 이미 받은 질문의 여러 위치를 한꺼번에 계산할 수 있습니다. 각 위치에서는 자기보다 뒤의 토큰을 가립니다.

마지막 입력 “는”의 출력으로 다음 토큰의 점수를 구합니다. 여기서 “서울”을 선택합니다. 이때 캐시에 들어간 것은 입력 네 토큰의 K와 V입니다.

이전 캐시가 없는 인과적 디코더의 예시입니다. 색칠한 칸은 참조할 수 있는 위치입니다. 칸의 밝기는 학습된 어텐션 점수가 아닙니다. 실제 첫 응답 시간에는 대기와 통신도 포함됩니다.

### [디코드 · Inference · Decode](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=decode)

“서울”을 새 입력으로 넣으면 앞의 네 토큰에서 저장한 정보를 읽어 “이다”를 예측합니다. 이 예시에서는 한 번에 한 위치씩 계산합니다.

방금 선택한 출력은 다음 계산에 입력될 때 K와 V가 생깁니다. 종료 토큰을 고르면 더 입력하지 않고 생성을 마칩니다.

단일 요청, 전체 문맥, 기본 자기회귀 생성 예시입니다. 여러 요청을 묶는 배치와 한 번에 여러 후보를 검증하는 투기적 디코딩은 생략했습니다. 새 위치도 자기 자신의 K와 V를 참조합니다. 입력 처리에서는 여러 위치를 병렬로 계산하고, 디코드에서는 한 요청의 다음 입력이 앞선 출력에 의존하므로 메모리에서 가중치와 캐시를 읽는 비용이 중요해집니다.

- Prefill · 입력 한국 / 의 / 수도 / 는 → 선택 서울 · 캐시 4개 위치

- Decode · 입력 서울 → 선택 이다 · 캐시 5개 위치

- Decode · 입력 이다 → 선택 . · 캐시 6개 위치

- Decode · 입력 . → 선택 종료 · 캐시 7개 위치

### [KV 캐시 · KV cache · Lifetime](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=cache)

각 층은 토큰을 처리할 때 키(K)와 값(V)을 저장합니다. 새 위치의 쿼리(Q)를 키와 비교해 얼마나 참고할지 정하고 그 비율로 값들을 섞어 읽습니다.

요청이 끝나면 그 요청의 참조를 해제합니다. 다른 요청이 쓰지 않는 공간은 다시 쓸 수 있습니다. 접두어 캐싱을 켜면 같은 입력 앞부분의 계산을 다음 요청이 재사용할 수도 있습니다.

한 층의 토큰 위치를 표시합니다. 접두어 재사용 예시는 입력 네 토큰을 한 블록으로 가정합니다. 실제 블록 크기, 공유 범위, 보관 시간은 엔진과 정책에 따라 달라집니다. 참조 해제는 메모리의 즉시 물리 삭제를 뜻하지 않습니다. 창 길이를 제한하면 오래된 위치가 더 일찍 빠질 수 있습니다.

- 요청 전 · 사용 중 0칸 · 종료 후 반납 정책에서 보관 0칸 · 접두어 재사용 정책에서 보관 0칸

- 입력 처리 · 사용 중 4칸 · 종료 후 반납 정책에서 보관 0칸 · 접두어 재사용 정책에서 보관 0칸

- 생성 중 · 사용 중 7칸 · 종료 후 반납 정책에서 보관 0칸 · 접두어 재사용 정책에서 보관 0칸

- 요청 종료 · 사용 중 0칸 · 종료 후 반납 정책에서 보관 0칸 · 접두어 재사용 정책에서 보관 4칸

- 공간 재사용 · 사용 중 0칸 · 종료 후 반납 정책에서 보관 0칸 · 접두어 재사용 정책에서 보관 0칸

### [루프 · Looped Transformer](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=13&lesson=loop)

보통은 서로 다른 블록을 차례로 거칩니다. 루프형은 같은 블록에 앞선 결과를 다시 넣습니다. 가중치 W는 공유하면서 중간 상태 h를 바꿔 나갑니다.

디코드는 다음 토큰으로 넘어갑니다. 여기서는 한 위치를 계산하는 동안 내부 상태만 여러 번 바꾸고, 마지막에 한 번 다음 토큰을 고릅니다.

h는 다음 블록에 넘기는 숫자 묶음이고 W는 블록의 가중치 한 세트입니다. 가중치를 공유하는 반복 블록만 비교한 연구 구조 예시입니다. 동일 크기의 블록을 가정하고 입출력층과 고정층은 제외했습니다. 반복 횟수만큼 연산은 남고, 구현에 따라 회차별 K와 V도 따로 필요합니다. 가중치 절감률로 GPU 수나 전력 절감률을 추정할 수 없습니다.

- 블록 계산 1회 · 일반형 가중치 1세트 · 루프형 1세트 · 토큰 선택 1회

- 블록 계산 2회 · 일반형 가중치 2세트 · 루프형 1세트 · 토큰 선택 1회

- 블록 계산 3회 · 일반형 가중치 3세트 · 루프형 1세트 · 토큰 선택 1회

- 블록 계산 4회 · 일반형 가중치 4세트 · 루프형 1세트 · 토큰 선택 1회

**학습 모델 → 입력 처리**  
공개 자료 · 첫 토큰을 기다리는 시간에는 요청 대기와 입력 처리 시간이 포함됩니다. 긴 입력은 보통 더 많은 계산이 필요합니다. 캐시로 재사용할 수 있는 문맥이 있으면 부담이 줄어듭니다. [inference](https://developer.nvidia.com/blog/demystifying-ai-inference-deployments-for-trillion-parameter-large-language-models/) [prefill](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)

**입력 처리 → 다음 토큰**  
공개 자료 · 응답이 길어지거나 동시 대화가 늘면 KV 캐시 사용량도 커집니다. 이 모델의 GPU당 288GB는 가중치와 연산용 메모리, KV 캐시 등이 나누어 씁니다. [inference](https://developer.nvidia.com/blog/demystifying-ai-inference-deployments-for-trillion-parameter-large-language-models/) [kvCache](https://docs.nvidia.com/dynamo/knowledge-base/concepts/system-architecture/disaggregated-serving)

확인할 점 · 판매 가동률 85%에서 감가상각을 포함한 손익분기 단가는 GPU 시간당 3.95달러입니다. NVIDIA가 발표한 MW당 최대 10배의 토큰 처리량은 특정 조건에서 GB200 NVL72와 비교한 값입니다. 매출은 토큰 가격과 실제 처리량에 달려 있습니다.

관련 기업 코드 · CRWV, MSFT, 017670

근거 · [inference](https://developer.nvidia.com/blog/demystifying-ai-inference-deployments-for-trillion-parameter-large-language-models/) [gpu](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) [prefill](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) [kvCache](https://docs.nvidia.com/dynamo/knowledge-base/concepts/system-architecture/disaggregated-serving) [attention](https://arxiv.org/abs/1706.03762) [linearMap](https://docs.pytorch.org/docs/stable/generated/torch.nn.Linear.html) [causalLM](https://huggingface.co/docs/transformers/en/tasks/language_modeling) [autograd](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html) [trainStep](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html) [cacheMath](https://huggingface.co/docs/transformers/en/cache_explanation) [cacheLife](https://docs.vllm.ai/en/latest/design/prefix_caching/) [loopDepth](https://arxiv.org/abs/2502.05171) [loopKV](https://arxiv.org/abs/2607.15456)

## 14 · 전체 사업비

### [공통](https://thesis-desk.github.io/market-briefing-next/dc/factory/#s=14)

9개 전산실 × 54랙 + 옥외 설비와 건물

컴퓨팅 랙에 외부망과 저장장치까지 더하면 초기 투자비의 약 70%입니다. 나머지는 전력·냉각·건물과 부지 등에 쓰입니다.

비용은 480V AC 기준 설계에 기존 가격 가정을 적용했습니다. 800V DC 전환에 따른 장비·공간·효율 차이는 금액에 반영하지 않았습니다. 투자비 탭에서 랙 가격을 바꿔 비중을 다시 계산할 수 있습니다. 지출을 합산한 순서는 설명을 위한 것으로 실제 지급 시기와 다릅니다.

가상 비용 모형 · 지붕을 생략한 가상 캠퍼스입니다. 건물 내부 랙 배치는 예시입니다. 비용은 AC 설계 기반의 추정값이며 800V DC 전환 증감은 제외했습니다.

**컴퓨팅 랙 → 총투자비**  
설계 가정 · GPU·HBM·NVSwitch 지출은 컴퓨팅 랙 매입액 안에 있습니다. 외부망과 저장장치, 건물과 전력 설비는 별도 항목입니다. 지출 총액과 각 단계의 누적액을 다시 합하지 않습니다. [epoch](https://epoch.ai/data/ai-chip-sales-documentation/methodology) [safra](https://oespecialista.safra.com.br/wp-content/uploads/2026/04/PROSPECT-34881-1.pdf#page=14) [bank](https://www.bancaditalia.it/pubblicazioni/qef/2026-1006/QEF_1006_26.pdf?language_id=1#page=38) [cost](https://ir.cushmanwakefield.com/news/press-release-details/2026/Cushman--Wakefield-Releases-2026-Data-Center-Development-Cost-Guide-Citing-21-Rise-in-Per-MW-Construction-Costs/default.aspx)

확인할 점 · 랙 가격이 10% 움직이면 총투자비가 3.6억 달러(6.2%) 움직입니다. 전기요금이 10% 올라도 감가상각을 넣은 연간 비용은 0.7%만 늡니다. 완성된 랙 매입액은 여러 부품사의 몫과 조립비를 함께 담고 있어 특정 기업의 수주액이나 이익으로 바로 환산할 수 없습니다.

근거 · [bank](https://www.bancaditalia.it/pubblicazioni/qef/2026-1006/QEF_1006_26.pdf?language_id=1#page=38) [safra](https://oespecialista.safra.com.br/wp-content/uploads/2026/04/PROSPECT-34881-1.pdf#page=14) [epoch](https://epoch.ai/data/ai-chip-sales-documentation/methodology) [cost](https://ir.cushmanwakefield.com/news/press-release-details/2026/Cushman--Wakefield-Releases-2026-Data-Center-Development-Cost-Guide-Citing-21-Rise-in-Per-MW-Construction-Costs/default.aspx) [scale](https://download.se.com/files?p_Doc_Ref=RD113DS&p_File_Name=RD113DSR1-VR.pdf&p_enDocType=Application+Notes#page=2) [eia](https://www.eia.gov/electricity/Annual/table.php?t=epa_02_04.html) [aerial](https://datacenters.google/intl/ja_ALL/discover-more/photo-gallery/)

## 기본 예산

금액 단위는 백만 미국 달러입니다. 시설 개발비 1,760에 연산 랙당 7.5와 부대 IT 1.05를 적용했습니다.

- 토지 · 140.8 (2.38%)

- 수전·배전 · 621.866667 (10.51%)

- 건물 · 281.6 (4.76%)

- 냉각·공조 · 445.866667 (7.54%)

- 컴퓨팅 랙 · 3645 (61.62%)

- 외부망·저장 등 · 510.3 (8.63%)

- 기타 시설비 · 269.866667 (4.56%)

초기 투자비 5915.3 · 연간 운영비 116.807158 · 전력량 887.158138 GWh/년. 평균 부하율 85%, PUE 1.2, kWh당 8.51센트 기준입니다. 운영비에는 감가상각·금융비·본사 간접비가 들어 있지 않습니다.

IT 장비를 5년, 시설을 20년 정액으로 상각하면 연간 비용은 1028.8이고, 판매 가동률 85%에서 GPU 시간당 손익분기 단가는 3.95달러입니다. 내용연수와 가동률은 가정이며 금융비는 넣지 않았습니다.

## 800V DC로 가면 달라지는 것

800V DC로 바꿀 때 달라지는 장비 구성입니다. 금액 모형은 480V AC 기준이며 이 변화를 반영하지 않습니다.

- **줄어드는 것** · 중앙 UPS, 480V 교류 배전반과 바닥 PDU, 랙의 교류 전원 선반

- **생기는 것** · 전력센터의 중앙 정류기, 천장 800V 버스웨이와 분기함, 직류에 직접 물리는 배터리 랙, 랙 안의 800→54V DC/DC 선반

- **그대로인 것** · 수전 변전소와 구내 특고압 배전, 저압 변압기, 랙 안 54V 버스바

전기 설비 총액은 거의 움직이지 않습니다. SemiAnalysis는 다섯 가지 구조 가운데 넷의 전기 설비를 MW당 360만~480만 달러로 추정합니다. 바뀌는 것은 총액이 아니라 돈이 가는 곳입니다.

랙 옆 전력 랙(사이드카)만 붙이는 초기 단계는 빠지는 장비가 없어 MW당 40만~50만 달러가 더 듭니다(같은 추정).

수전에서 칩까지의 누적 효율은 교류 기준 82.0%에서 사이드카 83.7%, UPS를 없애면 86.5%, 중앙 정류와 800V 배전까지 가면 86.9%입니다(같은 추정). NVIDIA는 54V 배전 대비 3~5% 개선을 예상하며 NVL72 적용 시점을 2027년으로 적었습니다.

Vera Rubin NVL72의 랙당 180~220kW는 3상 교류로도 공급할 수 있어, 이 세대의 800V는 필수가 아니라 다음 세대를 위한 선투자입니다(같은 추정).

NVIDIA의 800V 협력 명단은 전력 시스템(ABB·Eaton·GE Vernova·Hitachi Energy·Mitsubishi Electric·Schneider Electric·Siemens·Vertiv), 전원 부품(Delta·Flex·LITEON 등), 전력반도체(Infineon·Navitas·onsemi·STMicroelectronics·Texas Instruments 등)로 나뉩니다. 명단은 협력 발표이며 납품 계약이 아닙니다.

근거 · [semi800](https://newsletter.semianalysis.com/p/inside-the-800vdc-revolution-part) [dcPaper](https://dam-cdn.nvd.orangelogic.com/AssetLink/7rj0u54stc41tk6s57dbs2p0qdte5874.pdf) [hvdc](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories/) [dsx](https://blogs.nvidia.com/blog/from-megawatts-to-tokens-how-nvidia-maximizes-ai-factory-production/)

## 기업별 근거

### Digital Realty (DLR)

부지 개발·데이터센터 운영 · 설계 파트너

2025년 11월 미국 버지니아주 매너서스 캠퍼스에서 NVIDIA와 AI 팩토리 설계 및 냉각 기술을 공동 검증한다고 발표했습니다. [Digital Realty · 매너서스 캠퍼스 협력](https://investor.digitalrealty.com/news-releases/news-release-details/digital-realty-advances-ai-infrastructure-innovation-supporting)

전력 인입이 늦어지면 임대 개시도 밀립니다. 확보한 부지 중 전기를 실제로 공급받는 용량을 봅니다.

### 효성중공업 (298040)

송전망용 초고압 변압기 · 납품 사례

2026년 2월 미국 송전망 운영사와 765kV 변압기·리액터 공급 계약을 발표했습니다. 전력망 상류의 수주 사례입니다. [효성중공업 · 미국 전력망 수주](https://www.hyosungheavyindustries.com/en/brand/brand-now/journalism/1353)

초고압 설비는 운전 실적이 중요합니다. 전력망 증설 발주와 개별 데이터센터 발주를 구분해야 합니다.

### HD현대일렉트릭 (267260)

전력기기·배전기기 · 납품 사례

2026년 7월 북미 데이터센터용 전력·배전기기를 2028년까지 공급하는 기본계약을 발표했습니다. 계약 한도는 1조 1,212억 원입니다. [HD현대일렉트릭 · 북미 데이터센터 기본계약](https://www.hd-hyundaielectric.com/elect/ko/PR/newsView.jsp?commBoardSeq=6165)

고객이 공정에 맞춰 나누어 발주합니다. 계약 한도 중 실제 주문으로 확정된 금액과 인도 일정을 확인합니다.

### LS ELECTRIC (010120)

고압 배전반 · 납품 사례

2026년 5월 미국 데이터센터의 독립 전력망에 38kV급 배전반을 공급하는 약 6,400만 달러 계약을 발표했습니다. [LS ELECTRIC · 미국 데이터센터 배전반 계약](https://www.lselectricamerica.com/company/press/2696/ls-electric-wins-series-of-orders-for-microgrid-infrastructure-at-u-s-data-centers)

고객의 전압 규격과 납기에 맞춰야 합니다. 첫 현장 납품 이후 같은 고객의 추가 발주를 확인합니다.

### Eaton (ETN)

무정전전원장치·배전·800V 전력 시스템 · 설계 파트너

Vera Rubin DSX 표준 설계에 맞춘 Beam Rubin DSX로 전력 공급, UPS, 냉각과 제어 설비를 연결합니다. [Eaton · Beam Rubin DSX 설계](https://www.eaton.com/us/en-us/markets/data-centers/impact-of-ai-data-center-infrastructure/evolving-ai-architecture.html)

비상 전원을 얼마나 중복 설치하느냐에 따라 같은 IT 용량에도 필요한 UPS 수량이 달라집니다. 800V 중앙 정류로 가면 UPS 자리는 정류기와 배터리 랙으로 바뀝니다.

### Schneider Electric (SU.PA)

전력·냉각 설비 설계 · 설계 파트너

Vera Rubin NVL72용 10~12.4MW 전산실 설계에 냉수식 열 배출과 서버 액체 냉각을 결합했습니다. [Schneider Electric · Vera Rubin 표준 설계](https://www.se.com/us/en/work/solutions/ai-factory/reference-designs/)

표준 설계가 여러 현장에 반복 적용되는지, 고객이 장비를 분리 발주하는지 확인합니다.

### Skanska (SKA B)

데이터센터 시공 · 납품 사례

2026년 1월 미국 데이터센터 건설을 위한 2억 2,800만 달러 규모의 추가 계약을 발표했습니다. 발주처는 공개하지 않았습니다. [Skanska · 미국 데이터센터 추가 수주](https://www.skanska.com/group/en/media/press-releases/2026/skanska-signs-additional-contract-with-existing-client-to-build-a-data-center-in-usa-for-usd-228m-about-sek-2.2-billion)

계약마다 건물과 설비의 공사 범위가 다릅니다. 자재비 상승분을 누가 부담하는지도 확인합니다.

### Vertiv (VRT)

전원·액체 냉각 · 설계 파트너

2026년 3월 NVIDIA Vera Rubin DSX 표준 설계에 참여해 전력·냉각 설비의 동작을 시뮬레이션할 수 있는 모델을 공개했습니다. [Vertiv · Vera Rubin DSX 설계 참여](https://www.vertiv.com/en-us/about/news-and-events/corporate-news/2026/vertiv-brings-converged-physical-infrastructure-to-nvidia-vera-rubin-dsx-ai-factories/)

전원과 냉각을 함께 검증할 수 있습니다. 랙 제조사가 냉각 장비까지 공급하면 별도 계약 범위가 줄어듭니다.

### Delta Electronics (2308)

800V 전력 랙·DC/DC 선반 · 제품 보유

GTC 2026에서 800V DC 인로 660kW 전력 랙과 800V를 50V로 낮추는 1U 90kW DC/DC 선반(효율 최대 98.5%)을 전시했습니다. 이 시설의 납품 계약은 아닙니다. [Delta · GTC 2026 전력 랙과 DC/DC 선반 전시](https://www.delta-americas.com/en-us/news/walk-through-deltas-nvidia-gtc-2026-grid-to-chip-showcase)

NVIDIA의 800V 협력 명단에는 전원 부품사가 여럿 올라 있습니다. 랙 제조사가 전원 선반을 직접 설계하거나 복수 공급사를 쓰면 대당 단가가 내려갑니다.

### LG전자 (066570)

냉각수 분배 장치·칠러 · 제품 보유

2026년 9월 열 제거 용량 2.6MW급 냉각수 분배 장치(CDU)가 NVIDIA DSX Ready 요건을 충족했다고 발표했습니다. [LG전자 · CDU 검증 결과](https://www.lg.com/global/newsroom/lg-story/recognition/lg-electronics-2-5-megawatt-coolant-distribution-unit-qualifies-as-nvidia-dsx-ready-cdu/)

인증을 받은 뒤 현장 수주로 이어지는지가 관건입니다. 칠러와 CDU의 일괄 공급 여부를 봅니다.

### Dell Technologies (DELL)

수랭식 랙·서버 통합 · 납품 사례

2026년 6월 CoreWeave에 Vera Rubin NVL72 기반 PowerEdge XE9812 서버를 탑재한 PowerRack을 인도했다고 발표했습니다. [Dell · CoreWeave에 Vera Rubin 랙 인도](https://www.dell.com/en-us/blog/dell-first-to-ship-systems-built-on-nvidia-vera-rubin-platform-to-coreweave)

서버 가격에는 GPU 원가가 포함됩니다. 랙 매출과 함께 조립·검증·서비스에서 남는 이익을 확인합니다.

### Supermicro (SMCI)

수랭식 랙 통합 · 플랫폼 채택

2026년 9월 자체 액체 냉각 장치와 NVLink 6 스위치 트레이 9개를 통합한 Vera Rubin NVL72 랙의 출하를 발표했습니다. [Supermicro · Vera Rubin NVL72 랙 출하](https://ir.supermicro.com/news/news-details/2026/Supermicro-Now-Shipping-NVIDIA-Vera-Rubin-NVL72-Racks/default.aspx)

같은 GPU 구성이라도 냉각·배선·시운전 범위가 다릅니다. 고객 검수가 끝난 랙 수와 재고 회전을 봅니다.

### Foxconn (2317)

서버·랙 위탁 생산 · 납품 사례

2026년 11월 NVIDIA가 공급망 약정 확대를 발표하면서 Foxconn을 차세대 GPU·네트워크 플랫폼의 생산 파트너로 들었습니다. 랙별 물량과 고객은 공개하지 않았습니다. [NVIDIA · 공급망 약정 확대와 Foxconn의 생산 협력](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout)

조립은 여러 위탁 생산 업체가 나눠 맡습니다. 물량 배분과 액체 냉각 랙의 시험·출하 속도가 업체별 몫을 가릅니다.

### NVIDIA (NVDA)

GPU·NVLink·네트워크 · 플랫폼 채택

Vera Rubin NVL72에서 GPU 72개를 NVLink 6로 묶습니다. 랙 사이는 ConnectX-9 네트워크 카드와 Spectrum-X 이더넷으로 연결합니다. [NVIDIA · Vera Rubin NVL72 하드웨어](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)

랙 내부 통신은 GPU와 함께 설계됩니다. 랙 사이에서는 경쟁사 이더넷 스위치가 성능과 호환성을 입증해야 합니다.

### Amphenol (APH)

랙 내부 구리 연결 부품 · 이전 세대 사례

2024년 6월 NVIDIA의 Blackwell 세대 발표에서 인터커넥트 부품 공급사로 이름이 올랐습니다. Vera Rubin 세대 구리 카트리지의 제작사를 밝힌 공개 자료는 확인하지 못했습니다. [NVIDIA · Blackwell 세대 부품 파트너 발표 (2024.06)](https://nvidianews.nvidia.com/news/computer-industry-ai-factories-data-centers)

랙 안 구리 연결은 세대가 바뀔 때마다 커넥터 규격과 공급사 구성이 다시 정해집니다. 랙 간 구간이 광으로 넘어가도 랙 안은 구리로 남는지를 봅니다.

### SK하이닉스 (000660)

HBM4·CPU 메모리 · 제품 보유

2026년 9월 자사 12단 36GB HBM4와 96GB CPU 메모리 모듈(SOCAMM2)을 장착한 Vera Rubin을 전시했습니다. 양산 공급 비율은 공개하지 않았습니다. [SK하이닉스 · Vera Rubin 실물 전시](https://news.skhynix.com/en/tsmc-oip-conference-2026/)

메모리를 여러 층 쌓아도 완제품 수율이 높아야 합니다. 고객이 여러 공급사를 채택하면 업체별 물량은 수율과 가격에 따라 달라집니다.

### TSMC (TSM)

파운드리·첨단 패키징 · 플랫폼 채택

NVIDIA는 2026년 3분기에 양산 출하를 시작한 Vera Rubin NVL72와 Vera CPU에 TSMC의 5nm·3nm 공정과 CoWoS 패키징을 사용했다고 밝혔습니다. [NVIDIA · TSMC 생산 기술 채택](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout)

웨이퍼 생산과 패키징은 별도 공정입니다. 첨단 패키징 처리량과 수율이 출하량을 제한할 수 있습니다.

### 삼성전기 (009150)

연산·통신 칩용 기판 · 납품 사례

2026년 11월 NVIDIA와 연산 칩과 네트워크 칩에 쓰는 패키지 기판 공급 계약을 확대했습니다. Rubin 전용 물량은 공개하지 않았습니다. [삼성전기 · NVIDIA 기판 공급 확대](https://m.samsungsem.com/kr/newsroom/news/view.do?id=10702)

대형 기판은 미세한 회로를 만들면서 휨도 억제해야 합니다. 세종·부산 공장 증설 이후 양품 출하량을 봅니다.

### Arista Networks (ANET)

이더넷 스위치 · 제품 보유

7060XE7은 102.4Tb/s급 이더넷 스위치로, NVIDIA Spectrum-X와 경쟁합니다. 이 기준 설계에서 채택한 제품은 Spectrum-X입니다. [Arista · 7060XE7 사양](https://www.arista.com/en/products/7060xe7-series)

기존 네트워크 운영 소프트웨어를 유지하려는 수요와 고객이 범용 스위치로 교체할 가능성을 함께 봅니다.

### Broadcom (AVGO)

이더넷 스위치 칩 · 제품 보유

2026년 3월 102.4Tb/s급 Tomahawk 6 이더넷 스위치 칩의 양산 출하를 발표했습니다. Spectrum-X와 경쟁하는 스위치에 쓰일 수 있습니다. [Broadcom · Tomahawk 6 양산 출하](https://investors.broadcom.com/news-releases/news-release-details/broadcom-now-shipping-worlds-first-1024-tbps-switch-production)

스위치 완제품 가격에 칩이 포함됩니다. 제조사가 자체 칩을 쓰면 외부 칩 공급사의 몫은 줄어듭니다.

### Coherent (COHR)

광통신 부품·레이저 · 납품 사례

2026년 3월 NVIDIA가 Coherent의 레이저와 광통신 제품을 구매하는 비독점 계약을 발표했습니다. Rubin에 들어가는 수량은 공개하지 않았습니다. [NVIDIA · Coherent 광통신 부품 구매 약정](https://nvidianews.nvidia.com/news/nvidia-and-coherent-announce-strategic-partnership-to-develop-optics-technology-to-scale-next-generation-data-center-architecture)

짧은 구간은 구리 케이블을 쓸 수 있습니다. 광통신 연결 비중과 공급사별 주문량을 확인합니다.

### Lumentum (LITE)

광통신용 레이저 · 납품 사례

2026년 3월 NVIDIA가 20억 달러 투자와 레이저 부품의 수십억 달러 구매 약정을 담은 다년 계약을 발표했습니다. Vera Rubin 세대에 들어가는 수량은 공개하지 않았습니다. [NVIDIA · Lumentum 투자와 레이저 구매 약정](https://nvidianews.nvidia.com/news/nvidia-announces-strategic-partnership-with-lumentum-to-develop-state-of-the-art-optics-technology)

NVIDIA는 같은 달 Coherent와도 같은 형식의 약정을 맺었습니다. 레이저 공급이 두 곳 이상으로 나뉘면 물량은 수율과 증설 속도를 따라갑니다.

### Micron (MU)

HBM4·서버 SSD · 제품 보유

2026년 3월 Vera Rubin용 12단 36GB HBM4와 CPU 메모리 모듈(SOCAMM2), NVIDIA STX 저장장치용 9650 SSD의 양산을 발표했습니다. [Micron · Vera Rubin용 메모리 양산](https://investors.micron.com/news/press-release/2026/Micron-in-High-Volume-Production-of-HBM4-Designed-for-NVIDIA-Vera-Rubin-PCIe-Gen6-SSD-and-SOCAMM2-03-16-2026/default.aspx)

HBM과 CPU 메모리, SSD는 구매 조건이 다릅니다. 각 제품의 고객 인증과 실제 구매 물량을 따로 봅니다.

### 삼성전자 (005930)

HBM4·서버 SSD · 제품 보유

2026년 3월 Vera Rubin용으로 설계한 HBM4를 양산 중이라고 밝혔습니다. NVIDIA AI 인프라용 제품군에는 PCIe 6.0 기반 PM1763 SSD도 포함됩니다. [삼성전자 · GTC 2026 메모리 공개](https://news.samsung.com/global/samsung-unveils-hbm4e-showcasing-comprehensive-ai-solutions-nvidia-partnership-and-vision-at-nvidia-gtc-2026)

HBM4와 SSD의 공급 비율은 다를 수 있습니다. 각 제품의 출하 용량과 판매 단가를 함께 봅니다.

### NetApp (NTAP)

공유 스토리지 · 제품 보유

2026년 3월 Vera Rubin과 BlueField-4 기반의 NVIDIA STX 저장 설계 지원 계획을 밝혔습니다. STX는 추론 중간 결과를 저장하고 다시 읽는 구조입니다. [NetApp · NVIDIA STX 지원 계획](https://investors.netapp.com/news/news-details/2026/NetApp-Accelerates-Momentum-in-AI-Leadership-with-NVIDIA/default.aspx)

기존 저장 장비를 보유한 고객이 STX 지원 제품을 실제로 도입하는지, 자체 설계로 대체하는지 살핍니다.

### CoreWeave (CRWV)

작업 배치·GPU 임대 · 플랫폼 채택

2026년 9월 일부 고객에게 Vera Rubin NVL72 클라우드 서비스를 열고, 첫 고객인 Cognition의 실제 작업을 처리하기 시작했다고 밝혔습니다. [CoreWeave · Cognition의 Vera Rubin 이용 사례](https://www.coreweave.com/blog/cognition-becomes-first-customer-for-nvidia-vera-rubin-nvl72-on-coreweave-cloud)

여러 GPU를 동시에 배정할 때 생기는 유휴 시간을 줄여야 합니다. 임대 단가와 유료 가동률을 함께 봅니다.

### Microsoft (MSFT)

Azure GPU 클라우드 · 설계 파트너

2026년 3월 실험실에서 Vera Rubin NVL72를 가동하고 Azure 수랭식 데이터센터로 확대할 계획을 밝혔습니다. 당시 발표는 시험 가동 단계였습니다. [Microsoft · Azure의 Vera Rubin 시험 가동](https://blogs.microsoft.com/blog/2026/03/16/microsoft-at-nvidia-gtc-new-solutions-for-microsoft-foundry-azure-ai-infrastructure-and-physical-ai/)

같은 연산량도 자체 칩과 외부 GPU로 나눠 처리할 수 있습니다. 클라우드 매출 증가와 감가상각비를 비교합니다.

### SK텔레콤 (017670)

국내 AI 클라우드 · 설계 파트너

2026년 7월 NVIDIA와 협력해 SK하이닉스 HBM4를 탑재한 Vera Rubin 기반 AI 팩토리를 2027년부터 단계적으로 구축·가동할 계획을 밝혔습니다. [SK텔레콤 · 국내 Vera Rubin 도입 계획](https://news.sktelecom.com/228330)

상업 가동까지 전력 확보와 랙 설치, 고객 계약이 필요합니다. 착공 일정과 실제 임대 계약 용량을 확인합니다.

## 장비 용어

### 기판 부품과 관련 기업

부품 위치와 수량은 설명용입니다. 기업명은 관련 제품·개발 사례이며 Rubin 탑재 여부와 공급 물량은 확인하지 않았습니다.

- **VRM · 전압 조절 회로** · 제어 칩이 여러 전력단의 스위칭 시점을 조절합니다. 전류를 여러 경로로 나눠 공급하면서 GPU 코어에 필요한 낮은 전압을 유지합니다. [Infineon](https://www.infineon.com/products/power/dc-dc-converters/integrated-power-stages) · [MPS](https://media.monolithicpower.com/investor-relations/events/MPS_Investor_Overview_Q3_2026.pdf#page=18)

- **전력 인덕터** · 전원 회로의 스위치가 켜지고 꺼질 때 자기장에 에너지를 저장했다가 내놓아 GPU로 흐르는 전류의 변화를 줄입니다. [TDK](https://product.tdk.com/en/techlibrary/applicationnote/howto_power-inductors.html) · [Delta](https://filecenter.deltaww.com/IR/download/annual_report/2024annual.pdf#page=158)

- **MLCC · 적층세라믹콘덴서** · 세라믹과 금속 전극을 겹겹이 쌓은 부품입니다. GPU의 전류 수요가 급증하면 저장한 전하를 내보내 순간적인 전압 강하를 줄입니다. [삼성전기](https://www.samsungsem.com/global/product/application/ai-server.do) · [무라타](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter03-p3) · [TDK](https://product.tdk.com/en/techlibrary/applicationnote/mlcc-solution-for-data-center-psu.html)

- **고다층 PCB · 연산 보드** · CPU와 GPU, 메모리, 전원부가 올라가는 큰 기판입니다. 여러 층의 구리 배선으로 전력과 고속 신호를 전달합니다. [이수페타시스](https://www.petasys.com/kor/product/server.jsp) · [TTM](https://www.ttm.com/en/markets-we-serve/computing/capabilities)

- **FC-BGA · 패키지 기판** · GPU 패키지 안의 미세한 접점을 더 넓은 간격으로 펼쳐 아래쪽 격자 모양의 납땜 볼을 통해 보드와 연결합니다. [삼성전기](https://www.samsungsem.com/global/product/substrate/package-substrate/fcbga.do) · [이비덴](https://www.ibiden.com/ir/items/profile17_05.pdf) · [신코전기](https://www.shinko.co.jp/english/product/docs/substrate_EN.pdf)



### 장비별 설명

- **통로 끝 출입문** · 랙 앞쪽으로 공급한 찬 공기가 뒤쪽의 따뜻한 공기와 섞이지 않게 통로 끝을 막습니다. 이 문과 현장 표기는 모형입니다.

- **설비 바닥** · 장비의 하중을 지지하고 작업자가 이동할 공간을 확보합니다.

- **송전 철탑** · 세 상의 전선을 절연체에 매달아 떨어뜨려 놓습니다. 이 사례에서는 230 kV를 받습니다.

- **송전선** · 멀리서 고전압 교류를 가져옵니다. 전선 자체의 무게로 경간의 중앙이 아래로 처집니다.

- **옥외 개폐 설비** · 모선이 여러 회로를 잇고 차단기가 고장이 난 구간을 분리합니다.

- **중압 인입반** · 수전 변압기에서 들어온 34.5 kV 교류를 배전반의 공통 모선으로 보냅니다.

- **건물별 인출반** · 공통 모선에서 전력을 나눠 각 건물의 변압기 쪽으로 보내는 회로입니다.

- **보호 계전기** · 전류나 전압의 이상을 감지해 차단기에 회로를 열도록 신호를 보냅니다.

- **차단기 칸** · 금속 문 안에 차단기가 있습니다. 이상이 생긴 회로를 나머지 구간에서 분리합니다.

- **적층 철심** · 교류로 생긴 자속이 지나는 길입니다. 서로 절연한 얇은 전기강판을 겹쳐 철심 내부의 와전류 손실을 줄입니다.

- **철심 고정 프레임** · 철심과 권선이 움직이지 않도록 위아래에서 누르고 지지합니다.

- **바깥 1차 권선** · 이 강압 예시에서 230kV 전원을 받습니다. 원판 모양으로 감은 권선 사이에 냉각유가 흐르는 틈을 둡니다. 그림의 원판 수는 실제 권선 수와 다릅니다.

- **안쪽 2차 권선** · 철심에 더 가까운 권선입니다. 이 예시에서는 송전망에서 받은 전압을 낮춰 34.5kV로 공급합니다.

- **절연지와 절연통** · 기름을 머금은 절연재가 도체를 감싸고, 서로 다른 전압이 걸리는 권선 사이의 전기적 절연을 유지합니다.

- **냉각유 통로와 간격재** · 도체 사이에 간격을 두어 절연유가 축 방향과 반지름 방향으로 흐르며 열을 운반하게 합니다.

- **탭 인출선** · 권선 중간에서 여러 지점을 꺼낸 선입니다. 탭의 위치를 바꾸면 유효한 권선 수가 바뀌어 출력 전압을 조정할 수 있습니다. 모형에서는 전환 장치를 생략했습니다.

- **수전 변압기** · 1차와 2차 코일의 권선비로 교류 전압을 230 kV에서 34.5 kV로 낮추는 예시입니다.

- **옥외 차단기** · 전류가 들어오는 단자와 나가는 단자가 탱크 안의 차단부에서 이어집니다. 고장이 나면 해당 회로를 분리합니다.

- **변압기 부싱** · 전류가 흐르는 도체를 금속 외함에서 절연한 채 변압기 안으로 연결합니다.

- **변압기 방열기** · 얇은 금속판으로 공기에 닿는 면적을 넓혀 변압기의 열을 내보냅니다.

- **중압 배전선** · 구내에 34.5 kV로 전달합니다. 교류 배전 사례에서는 건물 근처에서 다시 480 V로 낮춥니다.

- **자동 절체기 · ATS** · 전력망과 발전기 중 사용할 입력을 선택합니다. 발전기가 안정되기 전에는 UPS 배터리가 부하를 지탱합니다.

- **주배전반** · 건물 변압기에서 받은 480 V 교류를 병렬 UPS로 나눕니다. 설계 113의 경로당 모선 정격은 5,000 A입니다.

- **상태 표시부** · 전력 변환 장치의 동작 상태와 이상 여부를 보여 주는 제어 화면입니다. 표시값은 설명용입니다.

- **전력 랙 프레임** · 전원 모듈과 전력 저장 장치를 연산 랙 옆에 따로 수용합니다. PowerDirect 5000의 폭 600mm와 높이 2,286mm를 반영했습니다.

- **전력 분배부** · 전력 랙의 교류 입력과 직류 출력을 분배합니다. 개별 배선의 경로와 접속부 형상은 사진을 참고한 예시입니다.

- **30kW 전원 모듈 선반** · 전원 모듈 여섯 개가 한 선반에 들어갑니다. 다섯 선반을 채우면 900kW 중 800kW까지 배전에 쓸 수 있습니다.

- **저장 모듈 선반** · 배터리 모듈은 정전 때, 커패시터 모듈은 순간적으로 부하가 증가할 때 전력을 보탭니다. 장착 수와 조합은 구성에 따라 다릅니다.

- **입출력 캐비닛** · 교류 입출력과 배터리 연결이 모이는 곳입니다. 정지형 스위치는 필요할 때 부하를 바이패스 경로로 넘길 수 있습니다.

- **250kW 전력 변환반** · 각 캐비닛 안에는 전력을 바꾸는 전자회로가 있습니다. 이 예시에서는 다섯 대가 합계 1,250kW를 담당합니다.

- **통풍구가 있는 전면 문** · 타공판으로 공기를 통과시키고 전면의 경첩으로 문을 엽니다. 캐비닛에 따라 경첩의 위치가 다릅니다.

- **무정전 전원장치 · UPS** · 정류기와 인버터로 전력을 변환합니다. 정전 시 배터리로 480 V 출력을 유지합니다. 한 경로에 1,250 kW 세 대가 병렬로 연결됩니다.

- **출력 배전반** · UPS 출력이 모인 뒤 여러 열의 배전반으로 나뉩니다.

- **원격 배전반 · RPP** · 각 랙으로 가는 100 A 분기 회로를 나누고 전류를 감시합니다.

- **밀폐형 버스덕트** · 금속 외함 안에 굵은 도체를 넣어 많은 전류를 배전반과 전력 변환 장치 사이에 전달합니다.

- **UPS 배터리** · 정류기 입력이 끊어져도 인버터에 직류를 보냅니다. 설계 113은 정격 부하에서 5분 기준입니다.

- **배터리 직류 케이블** · 배터리와 전력 변환 장치를 잇는 양극과 음극 배선입니다.

- **비상 디젤 발전기** · 정전 시 엔진이 발전기를 돌립니다. 전압·주파수가 안정되면 ATS를 통해 전력을 공급합니다.

- **조명과 지지대** · 작업 통로를 비추고 천장에 설비를 분리해 매답니다.

- **케이블 트레이** · 사다리 모양 받침이 케이블 무게를 지탱하고 전력선과 통신선을 분리합니다.

- **케이블 정리대** · 광점퍼의 여유 길이를 정리하고 커넥터에 걸리는 장력을 줄입니다.

- **광점퍼** · 모듈에서 나온 광신호를 전달합니다. 커넥터 뒤에 여유를 두고 완만하게 휘어 트레이로 올립니다.

- **교류 전력 케이블** · DGX 전원 선반에는 415~480V 교류가 들어갑니다. 사이드카 시연에서는 옆 랙에서 교류를 먼저 정류합니다.

- **냉각수 회수관** · 트레이에서 열을 흡수한 액체를 모아 CDU로 돌려보냅니다.

- **냉각수 공급관** · CDU가 식힌 액체를 랙 뒤 분배관으로 보냅니다.

- **실외 유체 냉각기** · 위쪽 팬이 양옆의 코일로 공기를 빨아들입니다. 설계 113의 목표는 시설 냉각수를 50°C에서 40°C로 식히는 것입니다.

- **증발 패드** · 표면에 흘린 물이 증발하며 공기를 먼저 식힙니다. 시설 냉각수가 흐르는 코일과는 분리되어 있습니다.

- **공랭식 칠러 · 냉동기** · 공조 냉수를 30°C에서 20°C로 식힙니다. 외기로 충분히 식히지 못하면 압축식 냉동 사이클을 이용합니다.

- **냉수 축열 탱크** · 칠러가 재기동하는 동안 저장한 냉수를 공급합니다. 설계 113은 두 시설 회로에 각각 탱크를 두어 5분을 확보합니다.

- **팬월 · 실내 공조기** · 여러 팬이 실내 공기를 냉수 코일에 통과시킵니다. 냉수는 20°C, 전산실로 나가는 공기는 약 26°C입니다.

- **공조 냉수 공급관** · 칠러가 식힌 20°C 냉수를 팬월로 보냅니다.

- **공조 냉수 회수관** · 실내 공기의 열을 받은 30°C 냉수가 칠러로 돌아갑니다.

- **열교환기 전열판** · V자 주름을 찍은 얇은 금속판입니다. 주름 방향을 번갈아 배치하면 물의 흐름이 바뀌고 열이 오가는 면적이 넓어집니다.

- **고무 가스켓** · 판의 가장자리를 밀봉하고 쓰지 않는 두 구멍 주위에 고리를 만듭니다. 이 틈에서는 한쪽 회로의 액체만 판을 따라 흐릅니다.

- **서버 측 유로** · 칩에서 열을 받은 액체가 위에서 아래로 흐르며 금속판에 열을 넘깁니다. 이 장면에서 주황색은 서버 측 회로를 뜻합니다.

- **시설 측 유로** · 시설에서 들어온 액체가 아래에서 위로 흐르며 옆 유로에서 건너온 열을 받아 갑니다. 이 장면에서 파란색은 시설 측 회로를 뜻합니다.

- **판형 열교환기 · CDU** · 금속판 양면으로 서버 쪽 액체와 시설 쪽 액체가 흐릅니다. 두 유체가 섞이지 않고 열만 넘어갑니다.

- **순환 펌프** · 배관과 콜드플레이트에서 생기는 압력 손실을 이겨 내도록 액체를 밀어 줍니다.

- **시설 냉각 배관** · 설계 113에서 실외 냉각기 쪽 공급은 40°C, 회수는 50°C입니다.

- **차단 밸브** · 배관의 흐름을 열거나 차단해 정비할 구간을 분리합니다.

- **배관 지지대** · 바닥에서 배관을 받치고, 클램프가 배관을 정해진 위치에 고정합니다.

- **압력계** · 해당 지점의 유체 압력을 표시합니다. 화면의 바늘은 예시입니다.

- **랙 단면** · 맨 위 트레이 후면의 접속구가 좌우 수직 매니폴드에 맞물립니다. 내부를 보기 위해 그 위의 장비는 생략했습니다.

- **냉각수 입구** · 후면 금속 커넥터로 공급수를 받아 트레이의 냉각부에 보냅니다.

- **냉각수 출구** · 냉각판을 지난 액체가 랙의 회수 매니폴드로 돌아갑니다.

- **트레이 손잡이** · 섀시를 잡고 랙에 밀어 넣거나 빼기 위한 금속부입니다.

- **내부 분배관** · 트레이 안에서 각 부품의 냉각판으로 냉각액을 나누고 회수합니다.

- **미드플레인** · 앞쪽 입출력 모듈과 뒤쪽 연산 보드의 접속부를 단순화했습니다.

- **연산 보드** · Vera CPU 한 개와 Rubin GPU 두 개를 한 조로 구성합니다.

- **전원 분배 보드** · 트레이 후면 중앙 클립이 54 V 버스바에 맞물려 받은 전력을 트레이의 여러 부품으로 나눕니다.

- **BlueField-4 DPU** · 저장망과 인프라 통신 처리를 맡아 CPU의 부담을 줄입니다.

- **시스템 관리부** · 전면의 관리 단자로 장비 상태와 제어 기능에 접근합니다.

- **SOCAMM** · CPU 한 개에 메모리 모듈 여덟 개가 연결됩니다. GPU 옆의 HBM4와 쓰임이 다릅니다.

- **E1.S NVMe 캐시 SSD** · 앞쪽 양옆에 두 개씩 네 개를 둡니다. 부팅용 드라이브는 별도입니다.

- **가용 GPU** · 점 한 개가 GPU 한 개입니다. 같은 랙 안의 빈자리만 합쳐서 쓸 수 있는 작업을 가정했습니다.

- **사용 중인 GPU** · 다른 작업에 배정되어 있습니다. 한 시점의 예이며 연간 판매 가동률과는 단위가 다릅니다.

- **할당한 자원** · 대기열의 작업에 GPU 묶음을 연결했습니다. 선은 소프트웨어의 배정 관계입니다.

- **작업 배정** · 소프트웨어가 가용 GPU와 필요한 자원을 대조해 작업을 배치합니다.

- **입력 토큰** · 문장을 토큰으로 나눠 모델이 처리할 숫자로 바꿉니다.

- **출력 토큰** · 다음에 올 토큰의 확률 분포로부터 하나를 선택합니다.

- **KV 캐시** · 이전 토큰을 처리하면서 계산한 키와 값을 저장합니다. 새 토큰을 만들 때 이 정보를 다시 씁니다.

- **다음 토큰 후보** · 모델이 계산한 점수로 다음 토큰의 확률을 구합니다. 막대 길이와 후보 수는 임의의 예입니다.

- **연산층의 중간값** · 큰 색판은 한 단계의 계산 결과, 작은 칸은 숫자 하나를 상징합니다. 색은 단계를 구분합니다. 크기와 밝기는 임의로 정했습니다.

- **옥외 탱크** · 캠퍼스의 유체 저장 설비를 보여 주는 예시입니다. 형식과 용량은 현장에 따라 다릅니다.

- **예비 발전 설비** · 외함 안에 발전 설비를 두고 배출 가스를 상부로 내보내는 예입니다. 대수는 설명용입니다.

- **전력 사이드카** · 랙 옆에서 415~480 V 교류를 800 V 직류로 정류합니다. 중앙 정류 설계와 구분되는 시연 사례입니다.

- **CDU · 냉각수 분배 장치** · 열교환기로 두 유체를 분리하고 펌프로 서버 회로를 순환시킵니다. CDU 보기에서 덮개 안을 볼 수 있습니다.

- **GPU 금속 덮개** · 실물 보드에서 보이는 외부 금속면입니다. 분해도에서는 덮개 아래의 실리콘을 펼칩니다.

- **공유 스토리지 선반** · 수직 캐리어에 SSD 24개를 끼우는 2U 외장 섀시의 예입니다.

- **통신 랙** · 여러 연산 랙을 잇는 네트워크 장비를 수용합니다.

- **매니폴드** · 공급관은 각 트레이로 액체를 나누고 회수관은 데워진 액체를 모읍니다.

- **콜드플레이트** · 칩과 맞닿는 금속판의 내부 통로로 액체가 지나가며 열을 가져갑니다.

- **Vera Rubin NVL72** · 연산 트레이 18개, 스위치 트레이 9개와 전원·냉각 장치가 한 랙에 들어갑니다.

- **전원 선반** · 교류를 직류 54 V로 바꿉니다. 선반당 6개 전원 모듈, 랙당 4개 선반을 장착합니다.

- **수랭식 직류 버스바** · 전원 선반이나 DC/DC 선반이 만든 54 V 직류를 각 트레이에 나눠 주는 대전류 도체입니다. 랙 뒤 중앙에 한 세트가 세로로 서 있고 각 트레이의 클립이 여기에 맞물립니다.

- **스위치 트레이 덮개** · 금속 판이 관리부와 냉각판 위를 덮습니다. 앞쪽으로 밀어 잠그는 구조입니다. 보강부 위치와 두께는 추정입니다.

- **연산 트레이 덮개** · 연산 보드와 냉각판 위에 씌우는 금속 판입니다. 고정 방식과 덮개의 세부 형상은 예시입니다.

- **덮개 고정 나사** · 윗덮개를 섀시에 고정합니다. 이 모형의 나사 모양과 간격은 추정입니다.

- **Torx T6 고정 나사** · 스위치 트레이 덮개를 섀시에 고정합니다. 나사 위치와 개수는 설명용입니다.

- **연산 트레이** · Vera CPU 2개와 Rubin GPU 4개가 계산합니다. 후면 커넥터가 NVLink 구리 배선에 맞물립니다.

- **NVLink 6 스위치 트레이** · 한 장에 NVSwitch 칩 4개가 있습니다. 9개 트레이가 랙 안 GPU 72개를 연결합니다.

- **관리 스위치** · 장비 상태를 읽고 관리 명령을 전송합니다. GPU가 계산 결과를 주고받는 연결과 분리됩니다.

- **NVLink 후면 접점** · 트레이를 밀어 넣을 때 랙 안의 구리 케이블 카트리지에 맞물립니다. 접점의 개수와 핀 무늬는 설명을 위한 근사입니다.

- **구리 케이블 카트리지** · 트레이 뒷면의 커넥터를 NVSwitch에 잇는 수동 배선 묶음입니다.

- **Vera CPU** · 작업을 준비하고 NVLink-C2C로 Rubin GPU 두 개와 데이터를 주고받습니다.

- **Rubin GPU** · 행렬 계산을 수행하고 36개의 NVLink 6 링크로 서로 다른 스위치 칩에 연결됩니다.

- **NVLink 6 링크** · GPU와 스위치 칩을 양방향으로 연결합니다. 화면의 선은 논리 연결을 나타냅니다.

- **관리부 배터리** · 공식 상면도에 표시된 전지입니다. 랙 전체에 전력을 공급하는 배터리와 규모와 용도가 다릅니다.

- **관리부 SSD** · 스위치 트레이의 로컬 저장장치입니다. GPU 학습용 공유 스토리지와 구분합니다.

- **스위치 냉각 배관** · 금속관과 짧은 호스가 스위치 칩 위 냉각판과 분배부를 연결합니다. 공개 상면도에서 보이는 외형을 따라 배치했습니다.

- **NVSwitch** · 72개 포트가 GPU 72개에 하나씩 연결됩니다. 목적지에 맞춰 데이터를 전달합니다.

- **ConnectX-9** · 랙을 벗어나는 연산 트래픽을 처리합니다. 이더넷 참조 설계는 모듈 하나에 어댑터 두 개를 넣습니다.

- **HBM4** · Rubin GPU 옆의 적층 메모리입니다. GPU 하나에 총 288 GB가 붙습니다.

- **베이스 다이** · 적층 메모리 아래에서 외부 신호와 DRAM의 데이터 전달을 중계합니다.

- **마이크로 범프** · 서로 다른 다이의 접점을 전기적으로 이어 주는 작은 돌기입니다. 위치와 수량은 설명용입니다.

- **TSV · 실리콘 관통 전극** · DRAM 실리콘을 수직으로 관통하는 도체입니다. 가장자리 일부를 드러내 그린 원리도입니다.

- **NV-HBI** · 두 연산 다이를 한 GPU로 작동하도록 연결합니다. 랙 내부의 GPU끼리 통신하는 NVLink와 역할이 다릅니다.

- **GPU 다이** · 패키지 중앙의 연산 실리콘입니다. Rubin GPU 하나에 다이 두 개가 들어갑니다.

- **인터포저** · 연산 다이와 HBM4 사이에 폭이 넓고 짧은 배선 경로를 제공합니다.

- **VRM · 전압 조절 회로** · 제어 칩이 여러 전력단의 스위칭 시점을 조절합니다. 전류를 여러 경로로 나눠 공급하면서 GPU 코어에 필요한 낮은 전압을 유지합니다. 관련 기업 예시 · Infineon · MPS

- **전력 인덕터** · 전원 회로의 스위치가 켜지고 꺼질 때 자기장에 에너지를 저장했다가 내놓아 GPU로 흐르는 전류의 변화를 줄입니다. 관련 기업 예시 · TDK · Delta

- **MLCC · 적층세라믹콘덴서** · 세라믹과 금속 전극을 겹겹이 쌓은 부품입니다. GPU의 전류 수요가 급증하면 저장한 전하를 내보내 순간적인 전압 강하를 줄입니다. 관련 기업 예시 · 삼성전기 · 무라타 · TDK

- **고다층 PCB · 연산 보드** · CPU와 GPU, 메모리, 전원부가 올라가는 큰 기판입니다. 여러 층의 구리 배선으로 전력과 고속 신호를 전달합니다. 관련 기업 예시 · 이수페타시스 · TTM

- **FC-BGA · 패키지 기판** · GPU 패키지 안의 미세한 접점을 더 넓은 간격으로 펼쳐 아래쪽 격자 모양의 납땜 볼을 통해 보드와 연결합니다. 관련 기업 예시 · 삼성전기 · 이비덴 · 신코전기

- **SN6600-LD** · Spectrum-6 수랭 이더넷 스위치입니다. 리프와 스파인 양쪽에 쓰일 수 있습니다.

- **OSFP 케이지** · 광모듈 또는 구리 케이블을 끼우는 금속 소켓입니다. 이 스위치에는 데이터용 소켓이 64개 있습니다.

- **광점퍼 · 연산망** · 이 예시에서는 광모듈 한 개에 두 가닥을 꽂습니다. 색으로 강조한 두 선은 선택한 GPU에서 서로 다른 망으로 이어지는 두 경로입니다.

- **OSFP 광모듈** · 전기 신호와 빛을 서로 변환합니다. 화면의 이중 포트 모듈은 두 연결을 각각 800Gb/s로 처리합니다.

- **MPO 커넥터** · 각 커넥터에 여러 가닥의 광섬유가 나란히 들어갑니다. 이 모듈은 단일 모드 광섬유를 사용합니다.

- **스위치 전원 접점** · SN6600-LD의 정격은 48V DC이고 입력 범위는 40~60V입니다. 800V 배전 구간과 전압이 다릅니다.

- **이더넷 광 연결** · 랙과 리프, 리프와 스파인을 잇는 연결입니다. 선의 개수와 굵기는 연결 구조를 설명하기 위한 예시입니다.

- **스파인 스위치** · 서로 다른 리프 스위치 사이의 트래픽을 전달하는 상위 스위치입니다.

- **리프 스위치** · 여러 랙의 네트워크 포트를 모아 같은 리프 또는 상위 스파인으로 전달합니다.

- **캐리어 잠금부** · 위쪽 버튼을 누르면 손잡이가 아래로 열리면서 드라이브가 내부 커넥터에서 풀립니다. 정비 시에는 제조사 절차를 따릅니다.

- **NVMe SSD** · 전원이 없어도 데이터를 보관합니다. 학습 데이터와 중간 저장 지점을 읽고 씁니다.

- **스토리지 서버** · 여러 연산 노드가 네트워크를 통해 공유 파일에 접근하도록 합니다.

- **전기실** · 배전반에서 전력을 회로별로 나누고 전력 변환 장치와 예비 전원을 연결합니다. 800V 직류안과 480V 교류안의 세부 장비는 다릅니다.

- **기계실** · 펌프가 시설 냉각수를 순환시킵니다. 배관으로 전산실 쪽 열교환기에서 받은 열을 건물 밖 냉각기로 보냅니다.

- **설비 복도** · 장비를 옮기고 점검할 수 있도록 전산실 양쪽에 폭 4m의 통로를 두었습니다. 위쪽으로 배관과 케이블이 지나갑니다.

- **통신실과 관제실** · 통신실에서 외부 광회선을 내부 네트워크와 연결합니다. 관제실에서는 전력, 온도, 누수와 장비 상태를 확인합니다.

- **반입실과 정비실** · 하역장에서 받은 장비를 풀어 검수하고 복도를 거쳐 전산실로 옮깁니다. 예비 부품은 가까운 창고에 보관합니다.

- **전산실** · 한 곳은 30 × 17m입니다. 연산 랙 54대와 통신 랙 32대, 랙 사이 통로와 냉각 장치를 포함합니다.

- **데이터센터 건물** · 건물 한 동은 10,404㎡입니다. 전산실 세 곳이 14.7%, 전기실·기계실 등 지원 공간이 85.3%를 차지합니다.

- **주차장과 반입 차량** · 작업자 차량과 트레일러로 건물의 크기를 가늠할 수 있습니다. 차량 수와 배치는 연출용입니다.

- **우수 저류지** · 지붕과 도로에서 흘러든 빗물을 일시적으로 모읍니다. 여기서는 냉각용 물과 분리한 가상 시설입니다.

- **캠퍼스 부지** · 가로 500m, 세로 360m입니다. 전산실 아홉 곳이 부지의 2.55%를 차지합니다.

- **중앙 정류기** · 교류를 직류로 바꿉니다. 여러 랙이 하나의 전력센터에서 800 V DC를 받는 구성입니다.

- **800 V 직류 버스웨이** · 전력센터의 정류기에서 랙 열 위까지 고전압 직류를 보내는 천장 덕트입니다. 랙마다 분기함에서 인입 케이블이 내려옵니다.

- **분기함** · 랙 인입 회로를 버스웨이에서 분기하고 보호합니다. 이 예시에서는 125A 분기 4개가 각기 다른 변환 선반을 공급합니다. 188kW를 나눠 맡으면 손실 제외 회로당 약 59A가 흐릅니다.

- **800 V 직류 배전로** · 정류기에서 랙까지 고전압 직류를 전달합니다. 전류를 줄여 구리 도체의 부담을 낮춥니다.

- **DC/DC 변환기** · 800 V 직류를 트레이에 필요한 낮은 직류 전압으로 변환합니다. 배치와 수량은 예시입니다.

- **에너지 저장장치** · 충전해 둔 에너지를 직류 모선에 공급합니다. 정전이나 부하 급증을 보완합니다.

- **양방향 전력 변환기** · 모선과 저장장치 사이에서 배터리 충전과 방전 시 전압과 전류를 조절합니다.

- **저압 교류반** · 변압기에서 낮춘 교류를 받아 정류 장치로 나눕니다. 800V 직류가 흐르는 곳은 정류기 출력 쪽입니다.

- **전력센터 변압기** · 구내 배전망의 34.5kV 교류를 정류기 입력에 맞게 낮춥니다. 철심을 둘러싼 세 원통은 각 상의 몰드 절연 권선입니다.
