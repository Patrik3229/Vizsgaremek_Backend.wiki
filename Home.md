# Setup információk

***

* API, Frontend, Vitest project `npm i` kiadása.
* A vizsgaremek_extras repóban van az adatbázisank a dump fájlja.
* Indítás előtt az env.example fájlból csináljon egy másolatot és nevezze el "env"-nek. Az `ADMIN_PASS` változó értékét írja át arra a jelszóra, amit használni szeretne a menedzser fiók jelszavaként.
> A jelszónak minimum 1 nagybetűt és 1 számot kell tartalmaznia, illetve minimum 8 karakter hosszú kell lennie.
* A `TOKEN_SECRET="<insert-jwt-signing-token-secret-here>"` helyére helyezzen el random stringet.
> A string tartalmazzon kis -és nagybetűt, illetve számot.
* Végül `npm start:dev` vagy `npm start:debug` paranccsal el lehet indítani a projektet.

***

[-- több információ itt --](https://github.com/EFanni05/Vizsgaremek_extras/wiki/Database)