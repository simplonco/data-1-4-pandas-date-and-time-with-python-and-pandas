---
title: "1.4 Pandas - Date and Time with Python and Pandas - Solution"
description: "Apprends à manipuler les dates avec le module datetime de Python et avec Pandas : conversion entre texte et date, formats d'affichage et calculs de durées."
show_toc: true
parent: "1.4 Pandas - Date and Time with Python and Pandas"
---

## Solution proposée

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-4-pandas-date-and-time-with-python-and-pandas/blob/main/challenge.ipynb). Ce n'est pas la seule possible, mais elle fonctionne !

```python
from datetime import datetime
from datetime import timedelta
import pandas as pd
import matplotlib.pyplot as plt
```

## Mission 1 : convert each string variable into datetime objects

> Convert each string variable into a datetime object.

```python
var1 = '2018-01-04'
date1 = datetime.strptime(var1, '%Y-%m-%d')
print(date1)
# 2018-01-04 00:00:00

var2 = '14/02/2019'
date2 = datetime.strptime(var2, '%d/%m/%Y')
print(date2)
# 2019-02-14 00:00:00

var3 = '14 03 20'
date3 = datetime.strptime(var3, '%d %m %y')
print(date3)
# 2020-03-14 00:00:00

var4 = '14/02/2019 21:30'
date4 = datetime.strptime(var4, '%d/%m/%Y %H:%M')
print(date4)
# 2019-02-14 21:30:00

var5 = '2018-01-04 at 18 hours and 48 min'
date5 = datetime.strptime(var5, '%Y-%m-%d at %H hours and %M min')
print(date5)
# 2018-01-04 18:48:00
```

Le format décrit la chaîne caractère par caractère : les séparateurs (`/`, espace, `at`, `hours and`…) s'écrivent tels quels. `%y` (minuscule) lit une année sur 2 chiffres : `20` devient `2020`.

## Mission 2 : convert the datetime object into string with precise format

> Display `var_date` in each of these formats: `15/02/2020`, `15-02-2020`, `15/02`, `2020-02`, `2020-02-15 at 20:05`.

```python
var_date = datetime.strptime('2020-02-15 20:05', '%Y-%m-%d %H:%M')

print(var_date.strftime('%d/%m/%Y'))
# 15/02/2020
print(var_date.strftime('%d-%m-%Y'))
# 15-02-2020
print(var_date.strftime('%d/%m'))
# 15/02
print(var_date.strftime('%Y-%m'))
# 2020-02
print(var_date.strftime('%Y-%m-%d at %H:%M'))
# 2020-02-15 at 20:05
```

`var_date.strftime(format)` est équivalent à `datetime.strftime(var_date, format)`, vu dans la ressource.

## Mission 3 : determine which date it was / it will be

> What month will it be in 7 weeks? What day of the week will it be in 3 days? What hour will it be in 100 hours? What date was 30 days ago? What date was 30 weeks ago?

Les résultats dépendent du moment où tu exécutes le code : ils seront différents chez toi.

```python
# Mois dans 7 semaines
print((datetime.now() + timedelta(weeks=7)).strftime('%B'))

# Jour de la semaine dans 3 jours
print((datetime.now() + timedelta(days=3)).strftime('%A'))

# Heure dans 100 heures
print((datetime.now() + timedelta(hours=100)).strftime('%H:%M'))

# Date il y a 30 jours
print((datetime.now() - timedelta(days=30)).strftime('%Y-%m-%d'))

# Date il y a 30 semaines
print((datetime.now() - timedelta(weeks=30)).strftime('%Y-%m-%d'))
```

Pour revenir dans le passé, on soustrait un `timedelta`. `%B` affiche le nom du mois et `%A` le nom du jour (en anglais par défaut).

## Mission 4 : with Pandas

> Convert the `DATE` column into a datetime format, then display the same chart. Are ticks on X-axis better printed?

```python
df = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-1-4-pandas-date-and-time-with-python-and-pandas/main/data/weather2019.csv")
df['DATE'] = pd.to_datetime(df['DATE'])
print(df['DATE'].dtype)
# datetime64[ns] (datetime64[us] avec Pandas 3)

fig, ax = plt.subplots(figsize=(20, 10))
ax.scatter(x=df['DATE'],
           y=df['MAX_TEMPERATURE_C'])
fig.show()
```

Avec des chaînes de caractères, Matplotlib place les 365 dates une par une sur l'axe des X, et les étiquettes se chevauchent. Avec des dates, il comprend que l'axe est temporel et n'affiche que quelques repères lisibles (un par mois).

> Display only rows for the month of June.

```python
df_june = df[df['DATE'].dt.month == 6]
print(df_june.shape)
# (30, 24)
```

L'accesseur `.dt` donne accès aux composantes d'une colonne de dates : `.dt.month`, `.dt.day`, `.dt.year`, `.dt.day_name()`… Le filtre garde les 30 jours de juin.
