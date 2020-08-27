[[줄리아 문서 번역하기]]

# TeX
 - http://www.tug.org/
 - http://www.ktug.org/

### 텍 sty 글꼴 설정
`translate-doc/tools/documenter.sty` 파일의 `setsansfont`, `setmonofont` 부분을 고칩니다.
 현재 지정된 글꼴은 IropkeBatangM, D2Coding 입니다.
 - IropkeBatangM  http://font.iropke.com/batang/
 - D2Coding  https://github.com/naver/d2codingfont

### 맥에서 PDF 생성하기
 * MacTeX-2020 설치
   https://tug.org/mactex/

```
translate-doc$ TRAVIS_TAG="1.5.1" julia make.jl pdf
```

 `translate-doc/_build/html/ko/latest/julia-1.5.1.pdf` 에 PDF 파일이 생성됩니다.