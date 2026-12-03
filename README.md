---
title: "1.4 Pandas - Date and Time with Python and Pandas"
description: "Apprends à manipuler les dates avec le module datetime de Python et avec Pandas : conversion entre texte et date, formats d'affichage et calculs de durées."
show_toc: true
---

## Introduction

Dans cette ressource, tu découvriras le type date en Python, la manière de transformer une chaîne de caractères en date ou vice versa,  
et les fonctionnalités qu'on peut utiliser avec le type date.

## Objectifs

- ✅ Apprendre à utiliser le format Date avec Python.
- ✅ Apprendre à utiliser le format Date avec Pandas

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.3 Pandas - Filtering"](https://simplonco.github.io/data-1-3-pandas-filtering/)

## Connaissances théoriques

### Un problème de temps

Les dates ont un format très compliqué à gérer par les langages informatiques. Les années comptent 365 jours (parfois 366), les jours comptent 24 heures, les heures comptent 60 minutes... Bref, rien n'est en base 10 ou en base binaire.

![](images/un-probleme-de-temps.jpg)

### Time avec Python

Avec Python, nous disposons d'une librairie dédiée pour gérer le format des dates : `datetime`.

```python
from datetime import datetime
```

Il y a 2 fonctions très importantes, qui fonctionnent de la même façon, mais en sens inverse :

* `strptime` : convertit une chaîne de caractères en format de date
* `strftime` : convertit le format de la date en chaîne de caractères

Il te suffit de spécifier le format de la date. Par exemple, pour convertir cette chaîne de caractères en date :

```python
# Le premier argument est ta chaîne de caractères
# Le deuxième argument est le format, ici, c'est un format anglo-saxon.
var_date = datetime.strptime('2018-01-04', '%Y-%m-%d')
```

`%Y` est pour l'année avec 4 caractères.

{% capture quiz_data %}
[{"question": "Selon toi, pourquoi c'est %m et non %M ?", "options": ["Parce que %M est toujours utilisé pour les minutes", "Parce que les développeurs ont fait une erreur"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

Tu peux utiliser `strftime` pour afficher une date, par exemple dans un format français :

```python
# Le premier argument est ton objet date
# Le deuxième argument est le format, ici, c'est un format français.
print(datetime.strftime(var_date, '%d/%m/%Y'))
# 04/01/2018
```

### Time avec Pandas

Avec Pandas, tu as 2 options. La plus simple est d'utiliser la fonction intégrée de Pandas :

```python
pd.to_datetime(df['DATE'])
```

C'est très simple, mais si ta colonne n'est pas dans un format standard, il est difficile d'adapter le format.

Une solution plus complète est d'utiliser la bibliothèque `datetime`. Ainsi, tu peux personnaliser le format comme tu le souhaites :

```python
df['DATE'].apply(lambda x: datetime.strptime(x, '%Y-%m-%d'))
```

Peut-être n'as-tu pas encore vu cette syntaxe `.apply(lambda x: ...)`. Ne t'inquiète pas, tu la verras très bientôt. Pour l'instant, tu peux simplement l'appliquer. Reste concentré sur les formats de date `%Y`, etc.
{:.alert-info}

### Opérations mathématiques sur les dates

Tu peux facilement ajouter un certain nombre de jours à une date avec la fonction `timedelta()`. Par exemple, essaie ceci :

```python
from datetime import timedelta
print(datetime.now() + timedelta(days=4))
```

{% capture quiz_data %}
[{"question": "Selon toi, quels seraient les bons codes pour savoir quelle date il sera dans 3 semaines ?", "options": ["print(datetime.now() + timedelta(weeks=3))", "print(datetime.now() + timedelta(days=21))", "print(datetime.now() + timedelta(hours=3))", "print(datetime.now() + timedelta(weeks==3))"], "correct": [0, 1]}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Resources

**List of format codes used to convert dates**

[https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)
{:.alert-info}

**Timedelta official documentation**

[https://docs.python.org/3/library/datetime.html#datetime.timedelta](https://docs.python.org/3/library/datetime.html#datetime.timedelta)
{:.alert-info}

## Challenge

Dans ce challenge, tu devras accomplir des missions pour apprendre à utiliser la bibliothèque `datetime`.  
Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [Type Date avec Python et Pandas](https://colab.research.google.com/github/simplonco/data-1-4-pandas-date-and-time-with-python-and-pandas/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

Commence par exécuter la cellule d'imports :

```python
from datetime import datetime
from datetime import timedelta
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
```

### Mission 1 : convert each string variable into datetime objects

The first variable is done for you as an example:

```python
var1 = '2018-01-04'
print(type(var1))
print(var1)

var_date = datetime.strptime('2018-01-04', '%Y-%m-%d')
```

Convert each of the following strings into a datetime object:

```python
var2 = '14/02/2019'
var3 = '14 03 20'
var4 = '14/02/2019 21:30'
var5 = '2018-01-04 at 18 hours and 48 min'
```

### Mission 2 : convert the datetime object into string with precise format

```python
var_date = datetime.strptime('2020-02-15 20:05', '%Y-%m-%d %H:%M')
print(var_date)
```

Display `var_date` in each of these formats:

1. `15/02/2020`
2. `15-02-2020`
3. `15/02`
4. `2020-02`
5. `2020-02-15 at 20:05`

### Mission 3 : determine which date it was / it will be

Starting from the current date and time:

1. What month will it be in 7 weeks?
2. What day of the week will it be in 3 days?
3. What hour will it be in 100 hours?
4. What date was 30 days ago?
5. What date was 30 weeks ago?

### Mission 4 : with Pandas

The `DATE` column has only string values. On a chart, the X-axis is not well displayed. Run this cell without modification:

```python
df = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-1-4-pandas-date-and-time-with-python-and-pandas/main/data/weather2019.csv")
fig, ax = plt.subplots(figsize=(20, 10))
ax.scatter(x=df['DATE'],
           y=df['MAX_TEMPERATURE_C'])
fig.show()
```

1. Convert the `DATE` column into a datetime format, then display the same chart. Are ticks on X-axis better printed?
2. Display only rows for the month of June.

### Critères de réussite

* Toutes les missions ont été réalisées

---

[Voir la solution](solution){:.alert-info}
