```sh
for f in *txt; do
   mv -- "$f" "${f%.txt}.pdf"
done
```

[Cómo renombrar archivos en Linux – Comando mv](https://www.hostinger.es/tutoriales/renombrar-archivos-linux)