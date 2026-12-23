# Проект по тестированию главной страницы сайта <a target="_blank" href="https://www.gismeteo.ru/">gismeteo.ru</a>
Привет 👋 меня зовут Артур Климов и это мой проект на курсе автоматизации тестирования на python в школе <a target="_blank" href="https://qa.guru">qa.guru</a>  

## Проект реализован с использованием  
![IntelliJ IDEA](https://img.shields.io/badge/IDE-IntelliJ%20IDEA-black?logo=intellij-idea) ![Selenoid](https://img.shields.io/badge/Selenoid-6A5ACD?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?logo=pytest&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-CI/CD-blue?logo=jenkins&logoColor=white) ![Allure Report](https://img.shields.io/badge/Allure%20Report-6A5ACD?logo=allure&logoColor=white) ![Allure TestOps](https://img.shields.io/badge/Allure%20TestOps-Cloud-2E8B57?logo=allure&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)

## Реализованы проверки  
### Автоматизированные:  
- [x] Проверка видимости логотипа
- [x] Проверка отображения элементов авторизации
- [x] Проверка открытия списка поиска местоположения
- [x] Проверка поиска
- [x] Проверка отображения пунктов меню
- [x] Пункт «Карты» активен после перехода  

### Ручные:  
- [x] Проверка кнопки "Новости"
- [x] Проверка футера

## Запуск на сервере jenkins с использованием selenoid
![Jenkins](images/jenkinsfull.png)
_________
### Параметризированный запуск  
![Jenkins](images/jenkinshowtostart.png)

## Локальный запуск
Перейти в папку с тестами 
```
cd tests
```
Запустить тесты текущего проекта подробно
```
pytest test_gismeteo_site_home_page.py -v 
```
Сделать отчет в аллюр
```
allure serve allure-results 
```

## Статистика по прохождению:
### Отчет Allure Testops
![TestOps](images/alluretestopsresults.png)  
### Ручные и автоматизированные тесты
![TestOps](images/alluretestopswithmanual.png) 

### Отчеты AllureReport
![Report](images/allurereportgraph.png)
### Вложения с результатами
![Report](images/allurereportreteardown.png)

### Отчет в мессенджер
![tg](images/resulttg.png)

### Отчет в Jira
Задача в jira https://jira.qa.guru/browse/NEWAPP-43 
![jira](images/jirareport.png) 


<!--
**Klim-812/Klim-812** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
