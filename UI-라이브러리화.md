UI를 만들다보니 공통되는 UI 부분이 있어서 라이브러리화를 시켰습니다.
아래의 directory 안에 공통되는 UI 부분들을 구현하고 라이브러리화 시켰습니다.
https://github.com/Jeonghyun109/NAVER-FE-SSR/tree/main/renderServer/components/common

1. common/header 폴더 안에는 가장 상단의 초록생 검색창 부분이 구현되어 있습니다.
모든 페이지에 동일하게 들어가는 부분이기 때문에 common 폴더 안에 넣고 라이브러리화 시켰습니다.

2. common/mainCard 폴더 안에는 Main Card에서 겹치는 부분을 담고 있습니다. Main Card란 링크에 접속했을 때 검색창 바로 아래에 보여지는 화면이며 검색 키워드의 정보들을 한눈에 볼 수 있다는 특징을 가지고 있습니다. Main Card를 보게 되면 상단의 부분이 모두 겹치는 것을 볼 수 있고 하단의 부분도 Similar Content를 추천해주고 있습니다. 따라서 공통된 이 부분들을 라이브러리화시켜 mainCard 폴더 안에 구현했습니다.

3. common/others 폴더 안에는 View Section과 News Secion의 공통적인 부분들을 담고 있습니다. 데모 링크에 접속해서 보게 되면 View Section과 News Section이 유사한 것을 볼 수 있는데 각각의 부분을 최소 단위로 나눠서 구현해두었습니다. 최소 단위로 구현해두었기 때문에 View Section, News Section 각각에서는 필요한 부분만 common/others 라이브러리에서 가져와 쉽게 구현할 수 있습니다.

데모 링크: http://ec2-3-17-186-117.us-east-2.compute.amazonaws.com:3000/