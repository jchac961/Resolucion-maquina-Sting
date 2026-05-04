# Resolucion-maquina-Sting
Maquina de la plataforma www.whoami-labs.com

Lo primero es iniciar la maquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 190600" src="https://github.com/user-attachments/assets/c1686821-8dc1-45f0-b0de-28c7c93e4f56" />

# Reconocimiento

Una vez iniciada la maquina vulnerable procedi a hacer un escaneo de puertos utilizando la herramienta nmap

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 190608" src="https://github.com/user-attachments/assets/8b93d635-2305-478e-be7e-0298f4769bf9" />

Dentro de los puertos que pude ver abiertos fueron: #22, #21, #80, #1433, #8080, #9000, #27017, #31337

En vista que dentro de estos puertos en el #80 estaba corriendo un servidor http procedi a verificar en un navegador a ver con que me encontraba

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 190805" src="https://github.com/user-attachments/assets/087e52e2-ac71-48e3-867c-d39123f025c0" />

Encontre un login el cual hice algunos intentos, entre pruebas sql, asi como tambien credenciales por defecto, entre las cuales utilice el user "admin" y como password "password" y obtuve acceso a la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 190914" src="https://github.com/user-attachments/assets/3edb9d3b-0710-48f7-b8ea-f8d066273dac" />

Despues de esto verifique el codigo de la pagina a ver si podia encontrar algo de importancia que me ayudara a poder ingresar a la maquina, pero no habia nada importante

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 191425" src="https://github.com/user-attachments/assets/2bf9bb4c-cced-4d70-b95a-bbd23952ddce" />

Luego de esto fui a hacer un fuzzing para ver que mas podia enncontrar ya que en estos tipos de laboratorios hay muchas maneras de desviar la atencion

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 191711" src="https://github.com/user-attachments/assets/92dfb1e1-75f7-4a2a-be0b-9427045aa121" />

Dentro de la pagina que subi anteriormente la captura teniamos una opcion donde podiamos ingresar alguns rutas para verifiar los logs en estas rutas, asi que procedi a ingresar algunas que son muy utilizadas a ver que podia encontrar

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 192716" src="https://github.com/user-attachments/assets/ed875d7a-0e33-4979-ab19-37fa4dc283b0" />

Dentro de la /etc/passwd pude encontrar algunos nombres de usuarios, asi  que procedi a crear un fichero con estos para mas tarde utilizarlos de ser necesarios

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 193002" src="https://github.com/user-attachments/assets/24a67b2f-93a8-4155-82fa-2baa1b9f7557" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 193231" src="https://github.com/user-attachments/assets/d2e177ea-f53b-442c-ab86-1061ffb6d611" />

Segui buscando mas información a ver si habia algo mas

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 193340" src="https://github.com/user-attachments/assets/72c13a77-139d-44ef-819d-4258be328426" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 193442" src="https://github.com/user-attachments/assets/ac162388-4200-4733-b0a6-2704c0182369" />

En vista que no encontraba nada util fui a buscar los resultados del fuzzing a ver si tenia algo mas de suerte, y pude encontrar en dos directorios .php información util

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 194135" src="https://github.com/user-attachments/assets/9e340343-e0e2-42a5-98a2-4ef3d6441ad4" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 195108" src="https://github.com/user-attachments/assets/da4f27e1-5c20-46ed-b3ab-ad1e05da2c22" />

Estos usuario y contraseñas los utilice para crear dos ficheros que iba a utilizar para tratar de hacer un ataque de fuerza bruta

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 195715" src="https://github.com/user-attachments/assets/8ea3e521-7332-45f5-9128-af8b84dcb9c8" />

Con poco esfuerzo obtuve un usuario con credencial

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 195822" src="https://github.com/user-attachments/assets/9240212c-94ad-470a-b1fa-c4a4cf5d211c" />

# Explotación

Luego de esto intente ingresar por el servicio ssh

<img width="1920" height="359" alt="Captura de pantalla 2026-05-03 200327" src="https://github.com/user-attachments/assets/3c3ff9e4-6b52-4852-af03-2b2891971012" />

Y obtuve acceso a la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 200342" src="https://github.com/user-attachments/assets/88c4a3aa-c2e3-4351-98a0-f3b06b82ca8c" />

# Escalada de privilegios

Luego de esto ingrese el comando sudo -l el cual nos permite ver los privilegios que tiene mi usuario actual para ejecutar comando como root, y si encontre algo que me llamo mucho la atencion

Que podia escalar privilegios utilizando el binario /bin/tar, asi que me fui a gtfobinds a buscar como podia obtenerlos, asi que los utilice

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 200811" src="https://github.com/user-attachments/assets/d4380e63-993f-4d74-be11-a34741a4bc94" />

# Resultados

Luego de estos ya teniendo la sesion iniciada como root procedi a buscar la flag, la cual no fue tan facil de encontrar como esperabamos; primero encontre una que a simple vista ya me marcababa que era fake

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 201313" src="https://github.com/user-attachments/assets/505c6763-6346-4e4f-9556-cd7cac69a026" />

Luego del primer intento me percate que solo tenia 5 intentos para ingesar flag asi que no tenia mucho margen de error, y claramente estaba definido como aparecia la flag que me servia

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 201326" src="https://github.com/user-attachments/assets/ae3f9cfe-3cd7-4862-8eb6-d930ff71347a" />

Segui buscando y encontre otra que tampoco me funcionaria pero decidi utilizarla a ver, quien sabe tambien podia ser desvio de atencion

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 201453" src="https://github.com/user-attachments/assets/f61f9f2c-c03b-49db-867f-f93534560a95" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 201542" src="https://github.com/user-attachments/assets/9e7e20fe-3d71-422d-a458-dfb218d68ca2" />

# Resultados

En vista que no encontraba nada de esta manera me fui a buscar l fag, primeramente usando el comando find,, el cual no me dio ell resultado que necesitaba, asi que procedi utilizando el comando grep el cual nos permite buscar dentro del contenido de un fichero, palabra o letras,, asi que utilice la palabra que tenia como pista de la flag, en la pagina de info de la maquina

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 202045" src="https://github.com/user-attachments/assets/9e5b4dd8-cffc-4b80-97ee-63328534629c" />

# POWNED

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-03 202033" src="https://github.com/user-attachments/assets/c3ad4e80-49f5-431a-9dc0-d2dc7a7e0049" />
