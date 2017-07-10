Coding up challenges is pretty similar to coding up normal exercises. This time, however, there is no course-chapter-exercise concept. Instead, challenges are simply grouped in pools. All challenges have to specified in Markdown files in the `challenges/` folder; you can choose the name of the markdown files, and choose the number of challenges per file; you're free to structure this.

## Repo structure

```
intro_to_r/
    pool.yml
    challenges/
        name_you_choose.md
        another_name.md
    README.md
```

Some clarifications:

- `pool.yml` specifies the title and programming language of the pool
- Challenges are stored in markdown files in the `challenges` folder.
- `README.md` is an optional but encouraged file that gives information about your repo.

## Challenges

### MultipleChoiceChallenge

A `MultipleChoiceChallenge` presents the student with a block of text that can be a statement or question, and the student has to select the correct option. It is possible to specify several assignment/options pairs; the backend will randomly pick from these. Which `[ ]` you specify which options are correct.

#### Example


    --- type:MultipleChoiceChallenge
    ## Choose the right answer

    *** =assignment1
    Which function convert a character string to uppercase?

    *** =options1
    - `upper()`
    - [`toupper()`]
    - `caps()`
    - `allcaps()`

    *** =assignment3
    Which function adapts the casing of a character string?

    *** =options2
    - `lower()`
    - `upper()`
    - [`tolower()`]
    - [`toupper()`]
    - `smallcaps()`
    - `allsmallcaps()`

If a student encounters this challenge, he/she gets to see either the first or the second assignment. The challenge backend will randomly select 3 incorrect options and one correct option to present to the student.

The `## Choose the right answer` bit is not required and can be used to keep your challenges organized and easily searchable. This information is nowhere used in the frontend nor backend.

Also notice that you can use markdown to specify the assignments and options. Here, we're dealing with function names, so we're using `backticks` to show the options in code tags.

### OutputChallenge

In an `OutputChallenge`, a student has to match code with the corresponding output, or match output with the corresponding code.

    --- type:OutputChallenge

    *** =code
    ```{r}
    x <- {{var1}}
    y <- {{var2}}
    {{fun1}}(x, y)
    ```

    *** =variables
    var1:
      - 'list(p = c(3, 9))'
      - 'list(q = c(8, 4))'
      - 'list(r = c(2, 6))'
    var2:
      - 'c(3, 4)'
      - 'c(1, 2)'
      - 'c(7, 5)'
      - 'c(8, 6)'
    fun1:
      - 'c'
      - 'list'

The `variables` here are specified with YAML syntax. More info about this at the bottom of this document.

If a student encounters this challenge, he/she gets to see either a 'target output' or a 'target code'. In the first case, four pieces of code will be automatically and randomly generated, of which only one option actually generates the target output. In the second case, four outputs will be automatically and randomly generated, of which only one option is the actual output of the target code.

All options are generated from the `code` template. It contains references to the variables with `{{ }}` notation.

#### Multiple Options

In some cases, you might want to specify several `code` templates:

    --- type:OutputChallenge

    *** =code1
    ```{r}
    x <- {{var1}}
    y <- {{var2}}
    {{fun1}}(x, y)
    ```

    *** =code2
    ```{r}
    x <- {{var1}}
    y <- {{var2}}
    z <- {{var3}}
    {{fun1}}(x, y, z)
    ```

    *** =variables
    var1:
      - 'list(p = c(3, 9))'
      - 'list(q = c(8, 4))'
      - 'list(r = c(2, 6))'
    var2:
      - 'c(3, 4)'
      - 'c(1, 2)'
      - 'c(7, 5)'
      - 'c(8, 6)'
    var3:
      - 'c(2, 1)'
      - 'c(4, 3)'
    fun1:
      - 'c'
      - 'list'

In this case, for the generation of each option, the backend will first randomly select one of the two templates, and next randomly fill it in based on the provided options for the variables. It's therefore perfectly possible that 2 out of four generated options come from the `code1` template, and the other two come from the `code2` template.

#### Anchoring

To limit the variability between the different options that are generated, it's possible to 'anchor' certain variables. Have a look at this example:

    --- type:OutputChallenge

    *** =code
    ```{r}
    x <- {{$var1}}
    y <- {{$var2}}
    {{fun1}}(x, y)
    ```

    *** =variables
    var1:
      - 'list(p = c(3, 9))'
      - 'list(q = c(8, 4))'
      - 'list(r = c(2, 6))'
    var2:
      - 'c(3, 4)'
      - 'c(1, 2)'
      - 'c(7, 5)'
      - 'c(8, 6)'
    fun1:
      - 'c'
      - 'list'
      - 'data.frame'
      - 'matrix'

By prepending `var1` and `var2` with `$`, we're slightly changing the way the four code-to-output or output-to-code options are generated. Instead of randomly selecting a value for `var1`, `var2` and `fun1` for each option, a value for `var1` and `var2` will only be chosen once. All the options that are generated will now use the same `var1`-`var2` combination, and only `fun1` will be varied for the different options.

This will typically be useful if you're working with data variables, and you don't want the different options to contain very different dummy data to start from. With anchoring, you prevent the options from being too different, but there's still a high degree of randomization, because the anchored variables are still randomly chosen in the first stage.

### BlanksChallenge

#### Standard BlanksChallenge

In a `BlanksChallenge`, the student is presented a 'required output', and has to completes the blanks of a script in such a way that, when executed, the script produces the same output as the required output.

    --- type:BlanksChallenge key:9v8inklg4su2kae6418twqaor

    *** =code
    ```{r}
    x <- {{_var1}}
    y <- {{_var2}}
    list(x, y)
    ```

    *** =distractors
    var1:
      - '{{var1}}'
      - 'c(5, 6)'
    var2:
      - '{{var2}}'
      - 'c(11, 12)'

    *** =variables
    var1:
      - 'c(1, 2)'
      - 'c(3, 4)'
    var2:
      - 'c(7, 8)'
      - 'c(9, 10)'

The `distractors` and `variables` are added with YAML syntax. Inside `code`, you have to prepend the variable name with a `_` if you want to turn this into a blank in the `BlanksChallenge` interface.

If a student encounters this challenge, the backend will randomly choose a value for `var1` and `var2`, and then generate a list of distractors. Suppose that the backend selects `c(1, 2)` for `var1` and `c(7, 8)` for `var2`, then the student is expected to fill in the blanks as follows:

    x <- c(1, 2)
    y <- c(7, 8)

And, next to the 'target blanks' (that the student has to fill in), four distractors will be added to the list: `c(3, 4)`, `c(5, 6)`, `c(9, 10)` and `c(11, 12)`. In the distractors section, you can specify both a variable and extra distractors. If you specify a variable, all other options, that are not the target, will be considered to add to the distractors list. The additional distractors you can add for each blank allow you to also specify distractors that you don't want to be used as 'target blanks'.

#### Free-form BlanksChallenge

You can also write up a BlanksChallenge without specifying distractors, like this example:

    --- type:BlanksChallenge key:9v8inklg4su2kae6418twqaor

    *** =code
    ```{r}
    x <- {{_var1}}
    y <- {{_var2}}
    list(x, y)
    ```

    *** =variables
    var1:
      - 'c(1, 2)'
      - 'c(3, 4)'
    var2:
      - 'c(7, 8)'
      - 'c(9, 10)'

In this case, a similar interface with blanks will be shown, but this time the student is not presented with options to fill in into the blanks. Instead, the student is required to type in the blanks.

#### Multiple Options

Similar to the `OutputChallenge`, it is possible to specify several `code` blocks in `BlanksChallenge`. When generating a view from the challenge, the challenge backend will start by randomly selecting one of these code blocks:

    --- type:BlanksChallenge key:9v8inklg4su2kae6418twqaor

    *** =code1
    ```{r}
    x <- {{_var1}}
    y <- {{_var2}}
    list(x, y)
    ```

    *** =code2
    ```{r}
    x <- {{_var1}}
    y <- {{_var2}}
    z <- {{_var3}}
    list(x, y, z)
    ```

    *** =distractors
    var1:
      - '{{var1}}'
      - 'c(5, 6)'
    var2:
      - '{{var2}}'
      - 'c(11, 12)'
    var3:
      - '{{var3}}'
      - 'c(17, 18)'

    *** =variables
    var1:
      - 'c(1, 2)'
      - 'c(3, 4)'
    var2:
      - 'c(7, 8)'
      - 'c(9, 10)'

    var3:
      - 'c(13, 14)'
      - 'c(15, 16)'

Of course, you can also specify multiple `codeX` blocks when you don't specify distractors, if you want to make a free-form `BlanksChallenge`.

## Context

In some cases, you want to be able to specify a bit more context with the challenge at hand. In the `MultipleChoiceChallenge`, you can use the `assignment` part for this. For the other challenge types - `OutputChallenge`, `WriteCodeChallenge` and `BlanksChallenge` - you can optionally specify a `context`. This context part will be parsed as markdown, and shown in a simple `div` at the top of the view. Take this example of a BlanksChallenge:

    --- type:BlanksChallenge key:9v8inklg4su2kae6418twqaor

    *** =context
    This is some extra context. You should only use this when it's _really_ required!

    *** =code
    ```{r}
    x <- {{_var1}}
    y <- {{_var2}}
    list(x, y)
    ```

    *** =distractors
    var1:
      - '{{var1}}'
      - 'c(5, 6)'
    var2:
      - '{{var2}}'
      - 'c(11, 12)'

    *** =variables
    var1:
      - 'c(1, 2)'
      - 'c(3, 4)'
    var2:
      - 'c(7, 8)'
      - 'c(9, 10)'

## Variables and values

In the examples above you have already seen how you can specify variables. You list a bunch of values for each variable name, and the backend will use them to randomly generate a view from a challenge. These variables are 'local', so they can only be referenced in the challenge where they are specified.

Instead of exhaustively specifying all the values - like all of the examples above - a variable's value can also be defined as an R or Python expression (depending on the language you're writing up a pool for). Take this example:

    --- type:BlanksChallenge
    ## Example of expression variables

    *** =code
    ```{r}
    vec <- {{var1}}
    {{_fun1}}(vec)
    ```

    *** =variables
    var1:
        - '!expr sprintf("c(%s)", paste(sample(-4:4, 4), collapse = ", "))'
        - 'c(1, 1, 1, 1)'
    fun1:
        - '!expr sample(c("var", "mean", "sd", "max", "min"), 1)'

When the challenge backend renders this kind of challenge and tries to find a valid value for `var1`, it will first execute the `sprintf(...)` expression. It will use the values that result from that as if they were hard coded values. This allows you to make the number of possibilities virtually endless. Notice that you can still specify hardcode values in addition to 'expression values', as the `'c(1, 1, 1, 1)'` example shows.

## `pre_challenge_code`

Often, you'll want to use a bit more advanced code for your expression values, and potentially reuse this. You can use the optional `pre_challenge_code` block for this. When the backend executes the expression to generate a value, it will first execute this code. You can think of it as initialization code. The challenge from previous section can thus be rewritten as:

    --- type:BlanksChallenge key:83M1seQDQFRouCP76MHOcLXIhAfD5tMUY1
    ## Example of expression variables

    *** =code
    ```{r}
    vec <- {{var1}}
    {{_fun1}}(vec)
    ```

    *** =pre_challenge_code
    ```{r}
    generate_vector <- function(x) {
      sprintf("c(%s)", paste(sample(-4:4, x), collapse = ", "))
    }
    ```

    *** =variables
    var1:
        - '!expr generate_vector(4)'
    fun1:
        - '!expr sample(c("var", "mean", "sd", "max", "min"), 1)'

The `pre_challenge_code` is also run before the student tries out code or does a submission when he or she is actually taking a challenge, so you can also use it to pre-initialize your workspace. This can be useful, for example, when you want students to interact with a complex data frame that requires a lot of code to set up, but that you don't want people to see. Take care, however, in using this feature, as it can reduce the overall understandability of your code. If you don't provide extra information in the context (see higher), this can lead to obscure challenges!

## YAML Syntax

To specify both variables and distractors, you have to use YAML syntax. YAML is powerful, but sometimes peculiar. **To make sure it always behaves as expected, we suggest you _always_ wrap every variable in single quotes. This will be easiest. This becomes a bit odd if you want to specify a string, with quotes:

    el1:
      - 'quotes not kept'
      - '"double quotes"'
      - "'single quotes'"
      - '"this isn''t a problem"'

To see how this particular piece of YAML is parsed, you can use http://yaml-online-parser.appspot.com/ to check. If you check out the JSON output for the example above, it will be:

    {
      "el1": [
        "quotes not kept",
        "\"double quotes\"",
        "'single quotes'",
        "\"this isn't a problem\""
      ]
    }

Here, it becomes clear that the first element indeed does not keep the single quotes, while the other ones do.
