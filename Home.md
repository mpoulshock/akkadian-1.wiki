# Overview

This document provides an introduction and informal syntax reference for the legal DSL, using examples that demonstrate the usage and functionality of the library.

Why would someone want to use this DSL as opposed to using Python directly to model legal rules? There are three primary reasons:

1. It lets you create a rulebase by defining and **composing functions**;
1. When applying the law to a fact pattern, it can identify any **missing information** that's needed to reach a conclusion; and
1. It provides an elegant way to model the kind of complex **temporal requirements** that are inherent in the law.

These are the key ingredients necessary for building large scale legal knowledge bases.

# Rules

A **rule** is a precise logical expression, rendered in code, of a requirement derived from the law. A collection of rules that are connected together is called a **rulebase**.

## Rules as Functions

In this DSL, rules are represented as user-defined Python functions:

```
def is_qualifying_relative(a, b):
    return And(age(a) < 18,
               age(b) >= 18,
               gender(b) == 'Female',
               Not(relationship(a, b) == "Child"),
               assessment_date() > Date(2000, 1, 1))
```
Note the capitalization of some function names, which is a departure from standard Python coding conventions (see below).

## Input Facts

Input facts, such as age, gender, etc. in the rule above, are indicated using the `In` function. For instance:

```
def age(p):
    return In("num", "age", p, None, "How old is {0}?")

def relationship(a, b):
    return In("str", "relationship", a, b, "How is {0} related to {1}?")
```
The first argument to `In` describes the type of fact: `str`, `num`, `date`, `bool`, or `list`. The second argument is the name of the fact being collected. The third and fourth arguments are the "subject" and "object", respectively (these can be `None` if not required). The final input is the question that should be asked to the user, with `{0}` substituted with the subject and `{1}` substituted with the object. 

## Tabular Rules

TODO 

## Conventions

Built-in Python functions should not be used in the legal rules, because they will not process objects with the temporal and truth value characteristics that are needed. Only DSL functions should be used in the legal rules.

DSL functions use CamelCase, to distinguish them from ordinary Python functions and from functions representing substantive rules of law. This is a deliberate departure from idiomatic Python code.

# DSL Objects

## Time Series 

A time series is a list of date-value pairs. Most functions in the DSL - such as Boolean, arithmetic, and comparison operators - can operate on time series objects.

### Creation

Time series are instantiated using the `TS` function, for example:
```
# Federal minimum wage for all covered, nonexempt workers
# Source: https://www.dol.gov/whd/minwage/chart.htm
def fed_min_wage():
    return TS({DawnOfTime: Stub,
               '1997-09-01': 5.15,
               '2007-07-24': 5.85,
               '2008-07-24': 6.55,
               '2009-07-24': 7.25})
```

A time series can also be constructed by composing a list of dates and a list of values, using the function `ComposeTS(<dates>, <values>)`. For example, another (arguably less readable) way to write the minimum wage rule above is: 

```
def fed_min_wage():
    return ComposeTS([DawnOfTime, '1997-09-01', '2007-07-24', '2008-07-24', '2009-07-24'],
                     [Stub, 5.15, 5.85, 6.55, 7.25])
```

### Internal Processing and Display

Behind the scenes, the DSL turns everything into a `TimeSeries` object for processing. There's little need for someone writing rules in the DSL to reference these objects directly, as higher-level functions are provided to manipulate them. However, `TimeSeries` are output whenever conclusions are drawn by applying rules to facts. In that case, the simplest way to understand the value of a `TimeSeries` is to wrap it with the function `Pretty`. For example, the expression:

```
print(Pretty(fed_min_wage()))
```
will return:
```
<TimeSeries>
 1900-01-01: Stub (100% certain)
 1997-09-01: 5.15 (100% certain)
 2007-07-24: 5.85 (100% certain)
 2008-07-24: 6.55 (100% certain)
 2009-07-24: 7.25 (100% certain)
</TimeSeries>
```

### Truth Values

Regardless of whether a particular value represents a Boolean, string, number, or date, it can also take on the following additional "truth values":

- `Null` - Indicates that lack of knowledge of the value of a variable
- `Stub` - Indicates a place in the rule tree in which the substantive rules that have not yet been defined

The precedence of these values in relation to the Boolean, string, number, or date values varies from function to function, as appropriate.

The following functions indicate when a time series has `Null` and `Stub` values:

- `IsNull(<ts>)` - True when the time series is `Null`
- `IsStub(<ts>)` - True when the time series is `Stub`

### Certainty Factors (CFs)

When the legal rules are applied to a fact pattern, the DSL keeps track of how certain it is of each conclusion. The certainty of an inference depends upon the certainty of the relevant input facts, and upon the way these facts are combined logically to generate conclusions. Certainty factors (CFs) are values between 0 (total uncertainty) and 1 (total certainty) and are accessed by the `.cf` field on a `V` object. CFs are determined by the following principles:

- If only one argument is relevant to a derived value, the certainty of the derived value is equal to the certainty of the relevant argument (_examples_: `Or(True, False)`, `And(True, False)`, `a * 0`).
- If a derived value depends upon arguments all of which are **necessary** to determine the derived value, the certainty of the derived value is the **minimum** of the certainty of the arguments (_examples_: `Or(False, False)`, `And(True, True)`, `f(a, b)`).
- If a derived value depends upon arguments each of which is **sufficient** to determine the derived value, the certainty of the derived value is the **maximum** of the certainty of the arguments (_examples_: `Or(True, True)`, `And(False, False)`, `0 * 0`).

Another way that a variable can become uncertain is if its value has been established probabilistically. For example, suppose there is a neural network that predicts whether someone is an employee as opposed to an independent contractor. The result of the neural network would be probabilistic, and this probability can be fed into the rulebase as a CF and propagated towards some higher-level conclusion, such as what tax laws apply to them.

CFs can be manipulated directly using the following functions:

- `GetCF(<ts>)` - Returns the certainty factors of the values in a time series
- `SetCF(<ts>, <cf>)` - Sets the certainty factors of a time series without changing its values
- `RescaleCF(<ts, <factor>)` - Scales the CFs of a time series by a given factor (can be used to set a maximum certainty on a rule)

## Facts

TODO

# Functions and Operators

## Logical Operators

The logical operators `And`, `Or`, and `Not` behave just as one would expect. The only unusual thing about them is that they have to be invoked as functions rather than infix operators (because Python does not allow the overloading of `and`, `or`, and `not`). For example:

```
And(a,
    b,
    Or(c,
       d),
    e)
```

## Conditionals

At present, there is one conditional function: `If(<test>, <result_if_true>, <result_if_false>)`. This should be used instead of Python's built-in `if-elif-else` statement.

## Math

The arithmetic operators, `+`, `-`, `*`, and `/`, work exactly as one would expect. Other mathematical functions suitable for use with time series are:

* `Ceil(x)`
* `Floor(x)`
* (TODO) `Remainder(x, y)`
* `Trunc(x)`
* `Exp(x)`
* `Log(x[, base])`
* `Pow(x, y)`
* `E`
* `Boole(<bool>)` - Returns 1 if `True`, otherwise 0

All of the functions above have the same behavior as their Python counterparts in the `math` module.

## Comparison

The comparison operators `>`, `>=`, `<`, `<=`, `==`, and `!=` can be used to test numeric, string, and date values.

## List

### Basic

* `Len(<list>)` - Counts the number of items in a list
* `Max(<list>)` - Returns the maximum value in a list
* `Min(<list>)` - Returns the minimum value in a list
* `Sum(<list>)` - Sums the values of a list
* `All(<list>)` - Returns true if every element of a list is `True`
* `Any(<list>)` - Returns true if any element of a list is `True`
* `Intersection(<list1>, <list2>)` - Returns the elements that list1 and list2 have in common
* `Union(<list1>, <list2>)` - Returns the union of lists 1 and 2
* `Complement(<list1>, <list2>)` - Returns list1 minus the items in list2
* `IntersectionQ(<list1>, <list2>)` - Indicates whether the two lists have any items in common
* `IsIn(<item>, <list>)` - Indicates whether the item is a member of the list
* `IsNotIn(<item>, <list>)` - Indicates whether the item is not a member of the list

### Higher Order

* `Map(<f>, <list>)` - Maps the function f to every element of a list, for example: `Map(lambda x: x * 2, [3, 5, 8])` would return [6, 10, 16]
* `Exists(<f>, <list>)` - Determines whether the test f is true for any element of the list
* `ForAll(<f>, <list>)` - Determines whether the test f is true for every element of the list

## Date

Dates are represented as strings in the form `'yyyy-mm-dd'`. The DSL includes a number of garden variety date functions:

- `'yyyy-mm-dd'` - A date literal
- `Date(<yyyy>, <mm>, <dd>)` - Constructs a new date
- `Day(<date>)` - Extract the day from a date
- `Month(<date>)` - Extract the month from a date
- `Year(<date>)` - Extract the year from a date
- `Now` - Returns the current date

Functions that return a date some interval from a given date:

- `AddDays(<date>, <n>)` - Returns the date n days from a given date
- `AddWeeks(<date>, <n>)` - Returns the date n weeks from a given date 
- `AddMonths(<date>, <n>)` - Returns the date n months from a given date 
- `AddYears(<date>, <n>)` - Returns the date n years from a given date

Functions that return the interval between two dates: 

- `DayDelta(<earlier>, <later>)` - Returns the number of days between two dates (if the later date is the first argument, the result will be a negative number)
- `WeekDelta(<earlier>, <later>)` - Returns the number of weeks between two dates (if the later date is the first argument, the result will be a negative number)

## Time Series Operations

### Constructing Boolean Time Series

* `TrueFrom(<date>)` - Returns a time series that is true on and after a given date, and otherwise false
* `TrueUntil(<date>)` - Returns a time series that is true before a given date, but false on and after that date
* `TrueBetween(<date1>, <date2>)` - Returns a time series that's true on date1 until date2, and otherwise false

### Value on a Given Date

* `AsOf(<date>, <ts>)` - Returns the value of the time series on a specified date
* `ToScalar(<ts>)` - Forces a `TimeSeries` object to become a scalar by returning the value of the first date-pair entry in the time series (note that the "scalar" could be a `list`).

### Testing Truth

* (TODO) `Ever(<ts>)` - Is the time series ever true?
* (TODO) `Always(<ts>)` - Is the time series always true?

### Change Dates

* (TODO) `DateLastTrue(<ts>)` - Returns the date T was last true, at any given date
* (TODO) `DateNextTrue(<ts>)` - Returns the date T is next true, as of any given date

### All-Time High and Low

* (TODO) `High(<ts>)` - Returns the all-time maximum value
* (TODO) `Low(<ts>)` - Returns the all-time minimum value

### Interval Count Relative to a Point in Time

* (TODO) `YearsSince(<date>)` - Creates a time series that counts years until/from a given date
* (TODO) `MonthsSince(<date>)` - Creates a time series that counts months until/from a given date
* (TODO) `WeeksSince(<date>)` - Creates a time series that counts weeks until/from a given date
* (TODO) `DaysSince(<date>)` - Creates a time series that counts days until/from a given date

### Absolute Time

* (TODO) `TheDate`
* (TODO) `TheYear`
* (TODO) `TheMonth`
* (TODO) `TheDayOfTheMonth`
* (TODO) `FirstDayOfTheMonth`
* (TODO) `LastDayOfTheMonth`
* (TODO) `DaysPerYear`
* (TODO) `DaysPerMonth`
* (TODO) `WeeksPerMonth`
* (TODO) `DayOfWeek`
* (TODO) `WeekdayQ`

### Truth Per Interval

TODO

### Elapsed Time

TODO

# Other

## Session Management

### Applying Rules

Substantive legal rules are applied to a fact pattern using the `Apply_rules(goals, facts)` function. Each goal must be expressed as a tuple containing the function name and the name of the arguments, and each fact is expressed as a `Fact` object. For instance:

```
Apply_rules([(tax.is_tax_dependent, 'Jon', 'Sami')], [Fact('Jon', 'age', 17)])
```
The `Apply_rules` function can be called without any factual assertions as follows:
```
Apply_rules([(tax.is_tax_dependent, 'Jon', 'Sami')])
```
The function returns an object that contains a variety of information about the determination, including the result, the certainty factor, and any missing information needed to resolve the goal(s). For example:
```
{
    'complete': False,
    'progress': 0.34, 
    'results': 
    [
        {
            'rule': "tax.is_tax_dependent('Jim', 'Lucy')"
            'result': None, 
            'certainty': 1, 
            'msg': 'None (100% certain)', 
            'complete': False
        }
    ], 
    'missing_info': 
    [
        ['num', 'age', 'Jim', None, 'How old is Jim? '], 
        ['num', 'age', 'Lucy', None, 'How old is Lucy? '], 
        ['str', 'gender', 'Lucy', None, "What is Lucy's gender? "], 
        ['str', 'relationship', 'Jim', 'Lucy', 'How is Jim related to Lucy? '], 
        ['date', 'assessment_date', None, None, 'What is the assessment date? ']
    ]
}
```

### Investigate

The `Investigate(goals, facts)` function has the same signature as `Apply_rules`. However, instead of returning a data structure, it initiates an interactive interview in the Python console. Here's an illustrative dialogue:

```
>>> Investigate([(tax.is_tax_dependent, 'Jon', 'Sami')])
How old is Jon? 4
How old is Soni? 32
Does Jon live with Soni for more than half the year? Yes
What is Jon's relationship to Soni? Child
True (100% certain)
```
This interview only collects information that's relevant to the conclusion, and it stops as soon as it has enough to determine an answer.

### Explanations

When you use the `Investigate` function to apply Akkadian rules to a fact pattern, Akkadian creates a **proof tree** that explains the reasons for its conclusion. The proof tree is displayed hierarchically, allowing the user to dive down into the chain of inferences that gave rise to the conclusion. For example, here's a transcript of an `Investigate` interview based upon a hypothetical rule set (the rule set is not shown). After the transcript, the proof tree is displayed:

```
How old is Jim? 16
How old is Lucy? 23
What is Lucy's gender? Female
Does Jim require an expedited application? No
How much is Jim paid per hour? 7
What is the assessment date? 2020-02-02
What is Jim's U.S. citizenship status? U.S. Citizen
How is Jim related to Lucy? Cousin

is_qualifying_relative(Jim, Lucy) = True
  age(Jim) = 16.0
  age(Lucy) = 23.0
  gender(Lucy) = Female
  meets_work_test(Jim) = True
    expedited_app(Jim) = False
    hourly_wage(Jim) = 7.0
    fed_min_wage() = 7.25
    assessment_date() = 2020-02-02
    age(Jim) = 16.0
    citizenship(Jim) = U.S. Citizen
  relationship(Jim, Lucy) = Cousin
  assessment_date() = 2020-02-02
```
How is it determined what data is displayed in the proof tree? Rule conclusions are only shown if they have the Python decorator `@explain` listed directly above the function definition. In this example, the `@explain` decorator was placed on top of the `is_qualifying_relative` and `meets_work_test` rules. Facts (here, questions answered by the user) are also included in the proof tree.


### Web Service API

A separate project will create a XML or JSON web service that provides the same functionality as `Apply_rules` and `Investigate`.

## Niche Features

### Stub

A **stub** is a rule condition that has not yet been defined in the rulebase. Stubs are denoted by the `Stub` function and used as follows:
```
def is_qualifying_relative(a, b):
    return And(age(a) < 18,
               gender(b) == 'Female',
               Stub)
```
If a stub condition turns out to be determinative to the ultimate conclusion, the DSL will return a conclusion of `Stub`.

### Balancing Tests (TODO)

Sometimes legal rules call for a variety of factors to be balanced against each other, to see which way the facts of a particular case tip the proverbial scale. Balancing tests are inherently subjective, but to the extent that they can be rendered deterministic, the DSL provides a way to implement them.

Balancing tests can be defined in the rules using the `BalancingTest` function. It takes the form `BalancingTest(<factor_1>, <weight_1>, <factor_2>, <weight_2> ...)`. If a particular factor is true, then the associated weight is counted towards the total weight. Weights can be defined using positive and negative numbers, and if the total weight exceeds 0, the function evaluates to `True`. Here's an example:

```
def forum_non_conveniens_applies():
    return BalancingTest(witnesses_in_jurisdiction, -2,
                         evidence_in_jurisdiction, -2,
                         undue_hardship_for_defendant, 3,
                         alternate_forum_available, 1,
                         expeditious_use_of_judicial_resources, -1,
                         choice_of_law_favors_juris, -1,
                         public_policy_favors_juris, -2)
```

### Topical Crossovers

TODO

### Counterfactual Rules

TODO

## Unit Tests

TODO
