# What is this?
This wiki serves as a main repository of high level terminology used by our group to work with data sources.

# How to use this Wiki
Like any other [vocabularies](https://lov.linkeddata.es/dataset/lov/vocabs/). Just define new terms for each concept that you want to measure or track, by creating new term.

## Convention

| Concept      | What is measured? | In what units it is measured? | What is mathematical domain ? |
| :---         |     :---:         |   :---:                       |   :---:                       | 
| [[Age]]      | time              | Year                          | **Real1DIntervalSize**        |
| [[Timestamp]]| time              | Date                          | **Real1DPoint**               |
| [[Distance]] | space             | LightYears                    | **Real1DIntervalSize**        |
| [[Clicks]]   | events            | AbsoluteFrequencies           | **Natural1DPoint**            |
| [[Pressure]] | force             | Pascals                       | **Real2DScalarField**         |
| [[Price]]    | exchange          | Euro                          | **Real1DPoint**               |
| ...          | ...               | ...                           | **...**                       |
| **Variable** | **Var-CATEGORY**  | **Var-MEASURE**               | **Var-DOMAIN**                |

Knowing the **Variable**, its **CATEGORY**, **MEASURE**, and mathematical **DOMAIN**, just translate that into a description like so:

`Variable#CATEGORY-MEASURE-DOMAIN`

When you write new concept to this wiki, you can access its URL by:

```python
import metawiki
metawiki.name2url('GH:wefindx/terms/Variable#CATEGORY-MEASURE-DOMAIN')
```

Take a look at the examples, of how these terms appear in pages like [[Age]], [[Timestamp]], ... [[Price]].

