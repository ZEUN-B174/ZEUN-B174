# Profile
```python
from dataclasses import dataclass, field

@dataclass
class ZEUN:
    name: str = "제언"
    major: str = "컴퓨터공학"
    mbti: str = "INFP"
    interests: list[str] = field(
        default_factory=lambda: ["프로그래밍", "게임 개발", "붕괴: 스타레일"]
    )
    skills: list[str] = field(default_factory=lambda: ["Python", "Ren'Py"])

    def status(self) -> str:
        return "하라는 공부는 안 하고 안티그래비티로 바이브 코딩 하는 중"
```

## 개요
프로그래밍을 배우는 평범한 대학생입니다. 개인적으로는 렌파이 게임 두 개를 만드는 중입니다. ~~이전 프로젝트는 결국 던졌습니다~~<br>
네? 아래에 이상한 게 있다고요? 에이 잘못 보신거겠죠...

## 웹사이트
| 설명 | 링크 |
| :----: | :---- |
| 본진 | https://zeun-b174.github.io/ |
| 자작 인터프리터 | https://zeun-b174.github.io/Lustyx/ |
| 자작곡 채널 | https://zeun-b174.github.io/ZASARI-24EDO/ |

<!---
ZEUN-B174/ZEUN-B174 is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
