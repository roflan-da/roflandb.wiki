## Копируем репозиторий  
`git clone https://github.com/roflan-da/roflandb.git`  
или  
`git clone git@github.com:roflan-da/roflandb.git`  

## Переключаемся на dev ветку
`git checkout dev -b origin/dev`

## Windows!!!
Если компилите под виндой и при запуске появляются ошибки о не найденных dll то либо прописываете в PATH путь до dll в папке mingw вручную, либо выполните таргет copyDLL, который скопирует нужные dll в папку с екзешником.

![copyDLL target](https://image.ibb.co/mJsKFf/image.png)