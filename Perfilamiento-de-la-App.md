# Perfilamiento 

Antes de crear las optimizaciones para evitar ANRs se evidencia que la ejecución del adapter y repository se ejecutaban sobre el hilo principal como se evidencia en la siguiente imagen.

<img width="1365" height="746" alt="image" src="https://github.com/user-attachments/assets/f1941c2b-e5ed-4e51-a5ae-36c7ccc041dd" />

Una vez realizado el ajuste implementando corrutinas en el Código evidenciamos que las peticiones hacia el servicio del backend se ejecutaban en un hilo independiente denominado DefaultDispatcher-worker-3, esto sumado a la implementación de cache con Room y SQLite se evidencia que los datos son cargados de cache y no realiza llamados al backend de manera innecesaria.

<img width="1363" height="760" alt="captura_de_pantalla_2025-11-14_193415" src="https://github.com/user-attachments/assets/76236a5c-a82b-447b-9fe8-2887ef58dafb" />

<img width="1356" height="804" alt="captura_de_pantalla_2025-11-14_194106" src="https://github.com/user-attachments/assets/d2a00efc-5e9c-42a5-a967-0f441b2069c5" />

<img width="1347" height="804" alt="captura_de_pantalla_2025-11-14_194223" src="https://github.com/user-attachments/assets/742ee45f-63d8-46d5-afad-c0dfe2ca8058" />

<img width="1079" height="166" alt="captura_de_pantalla_2025-11-14_192347" src="https://github.com/user-attachments/assets/5b92548c-269d-462b-8e03-945f01cd5151" />

