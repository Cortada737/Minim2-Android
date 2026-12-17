# EETAC Escape Insígnies del jugador (Android)

Aniol Cortada 
Segon mínim de DSA
Exercici 1

## Implementació

En prémer Insígnies al perfil, `HomeActivity` agafa l’identificador de la sessió i fa una petició `GET /user/{userId}/badges/` amb Retrofit.

El RecyclerView mostra una fila per insígnia. `ListAdapter` mostra el nom i descarrega la imatge amb OkHttp des de l’URL que retorna el servidor.

## Proves a l’emulador

Aniol (ID 2) — Mestre de les pistes i Explorador del campus.
Tim (ID 1) — Expert en cafè i Caçador de fragments.

En canviar de compte, la llista s’ha actualitzat. Els noms i les imatges coincideixen amb les respostes de Swagger.

