# 📌 Cómo Subir tu Trabajo a GitHub Classroom

En esta guía aprenderás a subir tus archivos a la tarea asignada en **GitHub Classroom**. No necesitas conocimientos previos de Git.

📌 **Enlace de la tarea:** [GitHub Classroom Assignment](https://classroom.github.com/a/uJrP7W1b)

## **1️⃣ Instalar Git y Configurar GitHub**
Si nunca has usado Git, primero debes instalarlo:

🔹 **Windows:**  
1. Descarga Git desde [git-scm.com](https://git-scm.com/downloads) e instálalo.  
2. Abre **Git Bash** y configura tu usuario:  
   ```sh
   git config --global user.name "Tu Nombre"
   git config --global user.email "tuemail@example.com"
   ```  

🔹 **Mac:**  
Abre la terminal y escribe:  
```sh
brew install git
```

🔹 **Linux (Ubuntu/Debian):**  
```sh
sudo apt update && sudo apt install git
```

## **2️⃣ Aceptar la Tarea en GitHub Classroom**
1. Ve al enlace de la tarea: [GitHub Classroom Assignment](https://classroom.github.com/a/uJrP7W1b).
2. Acepta la tarea y GitHub creará un repositorio privado para ti.
3. Copia el enlace del repositorio que te ha asignado GitHub.

## **3️⃣ Clonar el Repositorio en tu Computadora**
Abre una terminal y ejecuta:  
```sh
git clone <URL_DEL_REPOSITORIO>
```
Ejemplo:  
```sh
git clone https://github.com/TU-USUARIO/nombre-del-repo.git
```
Esto descargará el repositorio en tu computadora.

## **4️⃣ Agregar tus Archivos**
Copia o mueve los archivos que quieres subir dentro de la carpeta del repositorio.

Si necesitas crear un archivo desde la terminal:  
```sh
touch archivo.csv  # Crea un archivo vacío
```

## **5️⃣ Subir los Archivos a GitHub**
Ejecuta los siguientes comandos desde la carpeta del repositorio:  
```sh
git add .
git commit -m "Subiendo mi tarea"
git push origin main
```
🚀 ¡Listo! Tus archivos estarán en GitHub.

## **📌 Verifica tu Entrega**
1. Ve a tu repositorio en GitHub.
2. Asegúrate de que los archivos aparecen en la sección "Code".
3. (Opcional) Puedes actualizar tus archivos repitiendo los pasos 4 y 5.

Si tienes dudas, consulta en la clase o en la documentación de GitHub. ¡Éxito! 🚀
