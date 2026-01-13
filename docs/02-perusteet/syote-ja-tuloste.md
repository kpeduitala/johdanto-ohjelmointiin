# Syöte ja tuloste

Tässä osiossa opitaan ottamaan käyttäjältä syötettä ja yhdistämään se muuttujien kanssa.  
Peruskäyttö `print()` ja muuttujat löydät aiemmista osioista.

---

## Syöte käyttäjältä

```python
nimi = input("Anna nimesi: ")
ika = int(input("Anna ikäsi: "))
```

- `input()` palauttaa aina merkkijonon (`str`).  
- Muunnetaan `int()` kokonaisluvuksi tarvittaessa.

---

## Yhdistäminen ja tulostus

```python
print(f"Hei {nimi}, olet {ika} vuotta vanha!")
```

- f-string mahdollistaa muuttujien suoran upotuksen merkkijonoon.

---

## Harjoitus

1. Kysy käyttäjän nimi ja ikä  
2. Tulosta viesti `"Hei [nimi], olet [ikä] vuotta vanha"`  
3. Lisää laskutoimitus: seuraavan vuoden ikä