# Muuttujat

Tässä osiossa käydään läpi muuttujat ja tyypit.  
Perustiedot `print()` ja kommentit löytyvät Syntaksi-osiosta.

---

## Muuttujien luonti

```python
nimi = "Maija"
ika = 25
on_opiskelija = True
```

- `nimi` on merkkijono (string)  
- `ika` on kokonaisluku (int)  
- `on_opiskelija` on totuusarvo (boolean)

---

## Tyypin tarkistaminen

```python
print(type(nimi))  # <class 'str'>
print(type(ika))   # <class 'int'>
```

---

## Muuttujien käyttö

```python
print(f"Hei {nimi}, olet {ika} vuotta vanha")
```

- Käytetään f-stringiä muuttujien upottamiseen tekstiin.