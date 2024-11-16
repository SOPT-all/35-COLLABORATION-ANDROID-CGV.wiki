## 1. 변수
규칙: 명사, 카멜 케이스

예시: `val userName`, `var itemCount`

## 2. 함수
규칙: 동사, 카멜 케이스

예시: `fun fetchData()`, `fun saveUserInfo()`

## 3. Composable 함수
규칙: 의도 + 컴포넌트명 (UpperCamelCase)

예시: `@Composable fun CircularIconButton()`, `@Composable fun ShowUserProfile()`

## 4. 리소스 파일
규칙: 스네이크 케이스 (소문자)

예시: `background_image.png`, `user_profile_photo.xml`

## 5. 문자열 (String 리소스)
규칙: [where]_[what]

예시: `home_title`, `profile_username`

## 6. 아이콘 (Icon 리소스)
규칙: ic_[where]_[what]_[size].xml

size는 필요할 경우 크기를 명시
예시: `ic_home_add_24.xml`, `ic_profile_edit_48.xml`