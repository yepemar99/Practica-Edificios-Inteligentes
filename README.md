# 🏢 Práctica Edificios Inteligentes  
Guía para clonar el proyecto, trabajar en tu propia rama y subir tus cambios a GitHub.

## 🚀 1. Clonar el repositorio  
Ejecuta el siguiente comando para obtener el proyecto en tu equipo:

```bash
git clone https://github.com/yepemar99/Practica-Edificios-Inteligentes.git
```
###  1.1 Luego entra en la carpeta del proyecto:
```bash
cd Practica-Edificios-Inteligentes
```
## 🌿 2. Crear tu propia rama
```bash
git checkout -b nombre-de-tu-rama
```
Ejemplo:
```bash
git checkout -b juan-feature-sensores
```

# A partir de aquí puedes: 
## A. 🔄 3. Actualizar tu rama con los últimos cambios
```bash
git pull
```
## B. 📤 4. Subir tus cambios a tu rama
Agregar todos los cambios:
```bash
git pull
```
Crear un commit:
```bash
git commit -m "Descripción del cambio realizado"
```

Subir tus cambios a GitHub:
```bash
git push
```

## C. Hacer merge con master
Antes de unir tu trabajo con master, asegúrate de actualizar tu rama con lo último de la rama principal:
```bash
git pull origin master
```
Luego puedes crear un Pull Request en GitHub para fusionar tu rama con master.
```bash
git push origin master
```
