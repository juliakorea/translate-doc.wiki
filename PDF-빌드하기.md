[[줄리아 문서 번역하기]]

# TeX
 - http://www.tug.org/
 - http://www.ktug.org/

### 텍 sty 한글 설정
`translate-doc/deps/v0.7/Documenter/assets/latex/documenter.sty` 파일의 `setsansfont`를 고칩니다.

* 폰트 예제 
   - http://www.nixgon.com/nixgon-fonts
```
\setsansfont{NIXGONM-Vb}[Scale=1.3, Ligatures=TeX]
\setmonofont{Roboto Mono}[Scale=1.3]
\renewcommand{\familydefault}{\sfdefault}
\renewcommand{\baselinestretch}{1.9}
```

### 맥에서 생성하기
```
$ sudo tlmgr update --self

$ sudo tlmgr install latexmk luatex85 newunicodechar ctablestack minted fvextra ifplatform xstring tabulary
 unicode-math lato roboto

translate-doc$ julia0.7 make.jl pdf
```

 `translate-doc/_build/html/ko/TheJuliaLanguage.pdf` 에 PDF 파일이 생성됩니다.