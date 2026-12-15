## Práctica 2 (v2) · Pasarela de acceso con OpenVPN y Easy-RSA

###  Parte 0 · La red del laboratorio

#### 0.1 Adaptadores en VirtualBox

##### MV srv-ca con red interna:

<img width="605" height="91" alt="image" src="https://github.com/user-attachments/assets/dd1a320d-37b4-4f11-8faf-3f2f2742af5e" />

##### dmz-vpn con dos interfaces, net-externa y net-lan:

<img width="610" height="100" alt="image" src="https://github.com/user-attachments/assets/95d3472d-ab1a-4345-afb6-7c9d2a44d63f" />

##### srv-hmi con la red netlan:

<img width="1003" height="82" alt="image" src="https://github.com/user-attachments/assets/2784bb2e-6cb7-4512-ba47-4997d9786666" />

##### cliente:

<img width="923" height="85" alt="image" src="https://github.com/user-attachments/assets/07ee7510-01f3-4393-9099-3428ea0fee9c" />

#### 0.3 Ruta de retorno en srv-hmi

<img width="592" height="165" alt="image" src="https://github.com/user-attachments/assets/e96ece9c-7489-4632-ab37-c096e360ed1b" />

#### 0.4 Antes de montar nada: sin VPN no se llega

<img width="657" height="101" alt="image" src="https://github.com/user-attachments/assets/5ca9e975-e7c2-44e6-b825-50b4f759435e" />

### Parte 1 · Montar la CA con Easy-RSA y emitir los certificados

##### 1.1 Instalar Easy-RSA y preparar la PKI de la CA

<img width="930" height="207" alt="image" src="https://github.com/user-attachments/assets/2dfdc5ab-3194-4707-8e3e-f2a473e65597" />

##### Inicializa la PKI preparando la carpeta vacía en donde se guardará lo de la autoridad certificadora.


<img width="762" height="290" alt="image" src="https://github.com/user-attachments/assets/fe37ba03-59ee-4d94-b168-7efec22063f3" />

##### 1.2 Crear la CA


<img width="1076" height="286" alt="image" src="https://github.com/user-attachments/assets/5f31e85e-8185-4bdc-b496-6127de99164e" />

Confirmar:


<img width="1097" height="242" alt="image" src="https://github.com/user-attachments/assets/07f476f6-a3c8-48aa-b7d9-5502206c7753" />

#### 1.3 Certificado de la pasarela (servidor)
##### Paso A
<img width="1031" height="247" alt="image" src="https://github.com/user-attachments/assets/2f2a9ee5-8cc4-43dc-b25b-998bcc98262e" />

<img width="1100" height="133" alt="image" src="https://github.com/user-attachments/assets/8ced9b57-02af-4c2a-9774-080f395c52c8" />


<img width="972" height="250" alt="image" src="https://github.com/user-attachments/assets/bc441a8d-ef86-4dd4-8d99-422a33dd338f" />

<img width="1032" height="125" alt="image" src="https://github.com/user-attachments/assets/6d6f6b94-32ef-4455-922a-f34b71facb15" />


##### Paso B · Llevar la petición a srv-ca. Copia ~/easy-rsa/pki/reqs/vpn-gw.req a srv-ca (por ejemplo, a /tmp/) con scp o con una carpeta compartida de VirtualBox. Recuerda que solo se conecta el adaptador de gestión mientras copias.








