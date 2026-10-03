Два пробела в конце строки - конец параграфа

*Текст в звездочках*  
_Текст в подчеркиваниях_  
<em>Курсив<em>  
`<em>Курсив<em>`  

**Текст в двойных звездочках**  
__Текст в двойных подчеркиваниях__  
<strong>Жирный</strong>  
`<strong>Жирный</strong>`  

Обратный слэш `\` экранирует  
Ссылки `[Представление](урл)`  
(без представления, но выглядит как гиперссылка `<урл>`), например, `<https://github.com/>`: <https://github.com/>  
Картинки `![Замещение](урл)` (с восклицательным знаком)  
(`reference link [[урл|ref]]`)  

[Спецификация GitHub Flavored Markdown](https://github.github.com/gfm/)
<details>

<summary>Подробнее</summary>

### Заголовок3



```ruby
   puts "Hello World (код на Ruby)"
```

</details>

{% Text%}
<details>

<summary>Подробнее</summary>

### Заголовок3



```ruby
   puts "Hello World (код на Ruby)"
```

</details>
{% endText %}

```PlantUml
@Staruml
a--b: надпись
@enduml
```


```plantuml
test.puml
```

%%(plantuml) 'Заголовок
@startuml


<style>
node {
    RoundCorner 0
    MinimumWidth 400
}
leafNode {
    MaximumWidth 1000   
}
arrow {
    LineStyle 4
    LineThickness 0.5
    LineColor green
}
</style>
@enduml
%%

https://github.com/liski29/uml/blob/main/test.puml
```
![Пример](https://github.com/liski29/uml/blob/main/test.puml)
```

![Пример](https://github.com/liski29/uml/blob/main/test.puml)

```
![Ghbvth](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuNBAJrBGjLDmpCbCJbMmKiX8pSd9vt98pKi1IW80)
```

![Ghbvth](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuNBAJrBGjLDmpCbCJbMmKiX8pSd9vt98pKi1IW80)

Прокси-сервис PlantUML http://plantuml.com/server.html
(см. https://stackoverflow.com/questions/32203610/how-to-integrate-uml-diagrams-into-gitlab-or-github?newreg=42616d98e99b4a6fbe1906c67a9cbd41)

http://www.plantuml.com/plantuml/proxy?cache=no&src=https://github.com/liski29/uml/blob/main/test.puml

http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/plantuml/plantuml-server/master/src/main/webapp/resource/test2diagrams.txt
В формате Markdown на GitHub это будет выглядеть так:

![alternative text](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/plantuml/plantuml-server/master/src/main/webapp/resource/test2diagrams.txt)
Недостатком этого метода является невозможность указать формат SVG (по умолчанию используется PNG)., иВозможно, обойти упомянутую в комментариях ошибку кэширования не получится..