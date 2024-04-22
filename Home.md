# Setup információk

***

* API, Frontend, Vitest project `npm i` kiadása
* A vizsgaremek_extras repóban van a adatbázisank a dump fájlja
* Indítás előtt az env.example fájlból csináljon egy másolatot és nevezze el "env"-nek. Az ADMIN_PASS változó értékét írja át arra a jelszóra, amit használni szeretne a menedzser fiók jelszavaként.
> A jelszónak 1 nagy, 1 számot kell tartalmaznia és 8 karakter hosszú kell lennie
* És a `TOKEN_SECRET="<insert-jwt-signing-token-secret-here>"` helyezzen el random string-et
> A string tartalmazzon kis -és nagybetűt, illetve számot
* aztán `npm start:dev` vagy `npm start:debug`

***

[-- több infó itt --](https://github.com/EFanni05/Vizsgaremek_extras/wiki/Database)