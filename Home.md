Welcome to the docker_classes wiki!

Docker corre en Linux nativamente, si lo ejecutamos en otro sistema operativo se ejecuta un máquina virtual para ello.

Instalación en Windows 10

1. Ir a https://www.docker.com/get-started
2. Ejecutar instalador
3. Hacerse una cuenta en https://hub.docker.com/signup que es el repositorio público de Docker
4. Para iniciar sesión en [Docker Hub](https://id.docker.com/login/?next=%2Fid%2Foauth%2Fauthorize%2F%3Fclient_id%3D43f17c5f-9ba4-4f13-853d-9d0074e349a7%26nonce%3DeyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiI0M2YxN2M1Zi05YmE0LTRmMTMtODUzZC05ZDAwNzRlMzQ5YTciLCJleHAiOiIyMDIxLTA5LTAzVDEyOjI4OjMzLjY4MDM4ODUzNVoiLCJpYXQiOiIyMDIxLTA5LTAzVDEyOjIzOjMzLjY4MDM4OTQyM1oiLCJyZnAiOiJQUVdRcDFRZzd3X1NsVi1RWmVSWVpRPT0iLCJ0YXJnZXRfbGlua191cmkiOiJodHRwczovL2h1Yi5kb2NrZXIuY29tIn0.g5F5ioEK5wR3H7r-wYyafLCnUwPHttc8WBrVhdrqNZ8%26redirect_uri%3Dhttps%253A%252F%252Fhub.docker.com%252Fsso%252Fcallback%26response_type%3Dcode%26scope%3Dopenid%26state%3DeyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiI0M2YxN2M1Zi05YmE0LTRmMTMtODUzZC05ZDAwNzRlMzQ5YTciLCJleHAiOiIyMDIxLTA5LTAzVDEyOjI4OjMzLjY4MDM4ODUzNVoiLCJpYXQiOiIyMDIxLTA5LTAzVDEyOjIzOjMzLjY4MDM4OTQyM1oiLCJyZnAiOiJQUVdRcDFRZzd3X1NsVi1RWmVSWVpRPT0iLCJ0YXJnZXRfbGlua191cmkiOiJodHRwczovL2h1Yi5kb2NrZXIuY29tIn0.g5F5ioEK5wR3H7r-wYyafLCnUwPHttc8WBrVhdrqNZ8)
5. Para saber si tenemos Docker correctamente instalado escribimos en la terminal:

`docker --version`

En mi caso devuleve una respuesta como la siguiente:

_Docker version 20.10.6, build 370c289_

Si queremos más detalles:

`docker info`

Observaciones:

En _Preferences / Resources_ podemos ver cuántos recursos le estamos dando a la máquina virtual de Docker. (Mac)
