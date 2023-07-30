The following page shows some example calculations code for computing scores from the answers provided by the questionniare. Note that these scores should not be used for analysis as sometimes complex missing value checks are required which may not be performed by the module.

These calculations are done by the "Computed Twig" field in Drupal Webform. A nice video tutorial on the use of these computed elements is available [[here|https://www.youtube.com/watch?v=rRlTTkwdP_o]]

The computed twig examples shown in the following sections are learnt from this very useful page on [[computed twig for calculation page|https://www.drupal.org/docs/contributed-modules/webform/webform-cookbook/how-to-implement-calculations-on-webform-fields]] on Drupal.

# Principle

1. To add the value of the field in the calculation use the data.xxx notation where data. means the data of the xxx field. Please remember that xxx will be the KEY of the questionnaire element (field) and not the title. In practice this means for a question which reads as "What is the level of pain you had in the past 1 week" and the KEY "pain_q1" the value will be obtained when you use the variable data.pain_q1. This is an important gotcha and the reason why naming conventions are important for the questionnaire keys. 

2. Curly brackets are used to enclose the value in two ways. This is important to remember (see this [[page|https://twig.symfony.com/doc/3.x/templates.html]] for details):
 - {% ... %} will execute statements. Note the % signs inside the curly brackets. 
 - {{ .... }} will output the result of a calculation. Note the double curly brackers. 

# Examples

## Calculate Average
This code snippet is taken from the twigfiddle created by [[yce4ri|https://twigfiddle.com/yce4ri]]. This calculates the average of the values of the array called myValues. 

```
{% set myValues = [1, 2, 3,, 5] %}
{% set average = (myValues | reduce((sum, val) => sum + val, 0)) / (myValues | length) %}

{{ average }} {# 3 #}
```
## EORTC Symptom Score calculation

Example for C30 Pain score calculation. 

```
      {% set raw_score = (data.c30_q9+data.c30_q19)/2 %}
      {% set score = ((raw_score-1)/3)*100  %}
      {{ (score|round(1,'ceil')) }}

```

* The first line of the statement is calculating the raw score which is the average of the answers for Questions number 9 and 19. The set command is used to set the raw_score value to the average. 
* The second line is used to transform the score as in the EORTC scoring manual. Basically it is ((raw_score-1)/range)*100 where range is the difference between the highest and lowest values in the response option. In these two questions, for example the range is 3 as the highest value for the response option is 4 and lowest is 1. 
* The third line is just displaying the value after rounding off to one digit. Note the syntax {{ value | round }}. The pipe operator basically passes the value to the round function in twig. The 'ceil' argument is provided to the round function so that it rounds the value up. To see what this means in practice refer to the documentation [[here|https://twig.symfony.com/doc/2.x/filters/round.html]].

Note that these can be made into a single line but that makes the code very hard to read and understand. 

## EORTC Functional Scale calculation

In the following section we show the calculation for the EORTC QLQ C30 Role functioning score. 

```
      {% set raw_score = (data.c30_q6+data.c30_q7)/2 %}
      {% set score = (1 -((raw_score-1)/3))*100  %}
      {{ (score|round(1,'ceil')) }}
```
The logic is self explanatory and as compared to the symptom scale we basically reverse the score by subtracting from 1 in the second step. 

## EORTC Sexual Function Scale calculation

This tricky problem arises when a braching logic is used in the field to display other fields. In this case the fields are not shown to the user and implementing a simple calculation will throw an error. 

```
      {% if data.cx24_q54 is not empty %}
      {% set raw_score = (data.cx24_q54) %}
      {% set score = ((raw_score-1)/3)*100  %}
      {{ (score|round(1,'ceil')) }} 
      {% endif %}
```
 
In the above we are calculating the sexual enjoyment score only if the patient answers that they have been sexually active in the past 4 weeks. The first line therefore queries if the data.cx24_54 is not empty i.e. not shown to user and then implements the rest of the scoring system. Note the {% endif %} statement at the end as the calculation is placed inside a if else block. 