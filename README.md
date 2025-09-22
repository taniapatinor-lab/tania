# configura tu identidad si no lo hiciste antes
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"

# inicia repo
git init

# crea rama principal con nombre main (opcional pero recomendable)
git branch -M main

# añadir y commitear
git add .
git commit -m "Inicial: sitio estático"
Si ya tienes commits y quieres renombrar la rama:
git branch -m master main    # si tu rama se llamaba master
