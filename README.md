# Cod Reducere Carturesti

Un utilitar minimal, fara dependente, care returneaza cupoane cunoscute pentru Carturesti.

## Instalare

Pentru a-l folosi, instaleaza-l mai intai:

```bash
npm install cod-reducere-carturesti
```

## Utilizare

In Node:

```javascript
var codes = require('cod-reducere-carturesti')

console.log(codes)
```

Fiecare intrare are site-ul, codul, valoarea reducerii si o descriere scurta.

## Coduri active

| Cod | Reducere | Descriere |
| --- | --- | --- |
| `CART10` | 10% reducere | Reducere de 10% la carti |
| `BOOKWORM20` | 20% reducere | Reducere de 20% la literatura |

## Despre

Face parte din proiectul Cuponoman, un agregator de reduceri pentru magazine online din Romania.

Mai multe oferte gasesti la [https://cuponoman.ro/magazin/carturesti](https://cuponoman.ro/magazin/carturesti)...