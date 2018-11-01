Основная ветка разработки **dev**: https://github.com/roflan-da/roflandb/tree/dev
# Как делать дела
## Шаг 0

Смотрим номер таска 
![](https://image.ibb.co/kwubMV/1.png)

## Шаг 1
* Переключаемся на ветку dev.
* Создаём новую ветку.  
Имя ветки должно иметь вид формат "#<номер-таска>-<краткое-называние-без-пробелов>"  
Например ```git checkout -b "#7-change-hierarchy"```

## Шаг 2
Находясь в своей ветке, делаем таск. Коммитим все изменения.  
При первом коммите появится такая ошибка
```
fatal: The current branch #7-change-hierarchy has no upstream branch.
To push the current branch and set the remote as upstream, use
    git push --set-upstream origin #7-change-hierarchy
```
Копируем, вставляем, исполняем предложенную команду. При этом название ветки необходимо взять в кавычки  
```git push --set-upstream origin "#7-change-hierarchy"```

## Шаг 3
Готовый функционал либо сами мерджим в dev.  
Либо, пул ревест.
* Выбираем на гитхабе нашу ветку
![](https://image.ibb.co/ina5WV/2.png)
Жмякаем на кнопку
![](https://image.ibb.co/d7a5WV/3.png)

!!!ВАЖНО. Выбираем правильный проект, ветку **dev** и исполнителя.
![](https://image.ibb.co/eyVxBV/4.png)
Создаём пул реквест

## Как переключиться на ветку

1. ```git branch "name" "origin/name"```
2. ```git checkout "name"```

## Как запустить флекс с бизоном
1. ```bison parser_name.y```. Если не создаёт ```.h``` файл, то ```bison -d parser_name.y```
2. инклудим полученый хэдер в ```lexer.name.l```
3. ```flex lexer_name.l```
4. ```gcc lex.yy.cc parser_name.tab.c -O executable_name```