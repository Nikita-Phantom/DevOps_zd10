# DevOps_zd10


### Подготовка

Удаляем старые ресурсы из кластера

<img width="632" height="489" alt="image" src="https://github.com/user-attachments/assets/2829c70f-8ebb-4298-9693-d7eda72172f0" />


Скачиваем и устанавливаем Helm

<img width="1201" height="175" alt="image" src="https://github.com/user-attachments/assets/ca9f22de-f09b-45cb-80de-224d2968a254" />


создаем базовую структуру

<img width="595" height="411" alt="image" src="https://github.com/user-attachments/assets/896fe695-17b3-4cbc-bf53-a475efeb49f2" />


скачиваем и устанавливаем kompose

<img width="1264" height="164" alt="image" src="https://github.com/user-attachments/assets/4f6d1add-c819-438f-a909-5f2d222861b4" />


конвертируем

<img width="1072" height="598" alt="image" src="https://github.com/user-attachments/assets/705baa07-c29d-428a-a02e-a5f127b991bf" />


Конвертируем compose манифест helm chart

<img width="1091" height="664" alt="image" src="https://github.com/user-attachments/assets/4f2ac171-2006-4a9a-a2e2-d9bd38478a47" />


дорабатываем grafana-service.yaml

<img width="890" height="423" alt="image" src="https://github.com/user-attachments/assets/13bebd20-95ce-48f7-b322-57223ffc7654" />


Изменяем в Chart.yaml имя чарта

<img width="762" height="206" alt="image" src="https://github.com/user-attachments/assets/a484c2c2-cdc7-4db2-b1a9-7e669cdd7e49" />


упаковываем

<img width="865" height="74" alt="image" src="https://github.com/user-attachments/assets/7edaa305-a464-4ad9-a44a-63774981efce" />


Устанавливаем релиз с именем promgra

<img width="725" height="313" alt="image" src="https://github.com/user-attachments/assets/8164d9a8-6cbc-4b2c-aa67-d55de577856f" />


Проверяем работу релиза

<img width="1863" height="728" alt="image" src="https://github.com/user-attachments/assets/7ceeca0c-44ec-414b-8a21-82c0f32a50df" />



 Добавляем values к чарту

 <img width="920" height="388" alt="image" src="https://github.com/user-attachments/assets/fe62df55-578a-42ec-bb71-78fc5b19ed91" />


Производим апгрейд релиза

<img width="1261" height="408" alt="image" src="https://github.com/user-attachments/assets/e0774469-0e88-4279-8e91-7d530f3ae96f" />

<img width="733" height="184" alt="image" src="https://github.com/user-attachments/assets/f1f3202e-2f72-499c-92d5-32db21ffd14a" />

<img width="1862" height="357" alt="image" src="https://github.com/user-attachments/assets/e462c798-eebc-4954-964b-d47ee6611c67" />


Демонтаж релиза

<img width="645" height="71" alt="image" src="https://github.com/user-attachments/assets/cb9f2f1a-b4bc-46e7-a5b0-e03a767e56fb" />


Создаем kustomization.yaml

<img width="881" height="244" alt="image" src="https://github.com/user-attachments/assets/3ccd749a-19f4-418b-b552-05b8596c975e" />


Проверяем

<img width="634" height="1246" alt="image" src="https://github.com/user-attachments/assets/8c447029-5940-447f-bcd8-c6e354ba9b26" />


В dev и prod создаем kustomization.yaml

<img width="822" height="217" alt="image" src="https://github.com/user-attachments/assets/06370809-f357-4a27-ab56-eb93de483956" />

<img width="787" height="205" alt="image" src="https://github.com/user-attachments/assets/01f8d5d1-849b-411c-9820-49f485f67c3c" />


Проверка

<img width="690" height="1184" alt="image" src="https://github.com/user-attachments/assets/c82a671b-0b6e-4e8e-a358-542014660000" />

<img width="594" height="867" alt="image" src="https://github.com/user-attachments/assets/bd75953f-a8c4-4e1d-8c13-370e6e30c1d7" />


Для дев дописываем кастомайз

<img width="826" height="357" alt="image" src="https://github.com/user-attachments/assets/a60aad0b-ce5d-4df2-98f5-086661c2ad29" />


Создаем service-patch.yaml

<img width="796" height="131" alt="image" src="https://github.com/user-attachments/assets/9c881817-5cc9-456b-91ac-8b16ee948f0c" />


Проверка

<img width="578" height="639" alt="image" src="https://github.com/user-attachments/assets/d91e2d4b-909b-4139-a96c-82f5c68c5b9c" />


Применяем в кластер манифесты с dev кастомизацией

<img width="929" height="322" alt="image" src="https://github.com/user-attachments/assets/7e169a98-f004-4d46-a956-349863205094" />


Применяем в кластер манифесты с prod кастомизацией

<img width="936" height="547" alt="image" src="https://github.com/user-attachments/assets/dabc548e-e90b-4855-952c-0cbc01681c1c" />


Добавляем патч deployment-patch.yaml

<img width="857" height="386" alt="image" src="https://github.com/user-attachments/assets/d4727495-1ff5-443b-a879-ea743cef2d1b" />

<img width="827" height="192" alt="image" src="https://github.com/user-attachments/assets/5d61d4e7-56fb-4a3c-8888-31c547516700" />


Применяем в кластер

<img width="681" height="329" alt="image" src="https://github.com/user-attachments/assets/135329f5-3dc0-4f27-9c02-eb7024833d2d" />

Выносим имя сервера в переменные окружения для dev и prod

<img width="1157" height="567" alt="image" src="https://github.com/user-attachments/assets/09eba047-e9f6-4556-b439-ff10dedcbfd1" />

<img width="961" height="333" alt="image" src="https://github.com/user-attachments/assets/0df14354-e8c3-461f-993d-200a5853027f" />

<img width="877" height="334" alt="image" src="https://github.com/user-attachments/assets/88565c9d-56ae-48c2-ae93-0feae57d7c83" />


Пересобираем образ

<img width="1191" height="980" alt="image" src="https://github.com/user-attachments/assets/48ae0bd3-c295-4668-b2ca-a14338e5896e" />

<img width="500" height="249" alt="image" src="https://github.com/user-attachments/assets/a44d1839-a448-49b6-b8c4-b364c62e7cda" />


проверяем

<img width="928" height="91" alt="image" src="https://github.com/user-attachments/assets/737a5839-17c0-460d-b7c6-db08b8a0334d" />
