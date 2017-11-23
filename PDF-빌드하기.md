### 텍 한글 설정
`translate-doc/deps/v0.7/Documenter/assets/latex/documenter.sty` 파일의 `setsansfont`를 고칩니다.

* 폰트 예제 
    - http://www.nixgon.com/nixgon-fonts
```
\setsansfont{NIXGONM-Vb}[Scale=1.3, Ligatures=TeX]
\setmonofont{Roboto Mono}[Scale=MatchLowercase]
\renewcommand{\familydefault}{\sfdefault}
\renewcommand{\baselinestretch}{1.7}
```

### 맥
```
$ sudo tlmgr update --self

$ sudo tlmgr install latexmk luatex85 newunicodechar ctablestack minted fvextra ifplatform xstring tabulary
 unicode-math lato roboto

translate-doc$ julia0.7 make.jl pdf
```

`translate-doc/_build/html/ko/TheJuliaLanguage.pdf` 에 PDF 파일이 생성됩니다.