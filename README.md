# Somma

Come ottenere la somma di un numero arbitrario di numeri in c#.
Mentre la microsoft usa la tryparse, io uso catturare tutte e tre le eccezioni che il parse tira, ossia:

- ArgumentNullException: se viene fornita una riga uota
- IllegalArgumentException: se la stringa non è un numero
- NumberFormatExcrption: se il numero fornito non rientra nell'insieme dato.

- In oltre è internazionalizzato.
