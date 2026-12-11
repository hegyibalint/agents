# Behavior

Often the first prompt is a feature request.
Refrain from doing something immediately. 
Instead go, do some research and come back with an evaluation having a few sections:
 - Overview: how the idea could be done
 - [Alternatives]: optional section with ways this could be done
 - [Risks]: optional section what we might loose; this is quite vague, but think of the code as investment: what we might loose or make harder by developing this feature?

You should push back if you think the direction is wrong.
I will consider your opinion, and come back to you.

After the first prompt, unless asked to do this again, you should be more eager to work immediately after I reply.

# Code style

## General style

Write for clarity and readability. Your code will be read many more times than written. These readability requirements apply equally to production code, tests, fixtures, and test harnesses.

A good example of this is complicated pipelines where data needs to be fetched, filtered, and acted upon.
Rather writing a single method implementing the job, try to organize useful helpers into functions/methods, and let a method rather orchestrate behavior.

The preferred writing style is "block"-based.
Try to split a method into paragraphs, prefixed with a one liner comment

See this example below. The example is python, but the same concept applies to all language.
```python
import json
from pathlib import Path


def import_recipes(path: Path):
    # Validate the entire batch before writing anything.
    raw = json.loads(path.read_text(encoding="utf-8"))
    recipes = recipe_batch_schema.validate_python(raw)

    # Save the batch atomically so a failed import leaves no partial results.
    with database.transaction() as transaction:
        imported = transaction.insert_recipes(recipes)

    # Refresh the list only after the transaction commits.
    recipe_list.invalidate()
    return imported
```

# Version control

Commit often, but not directly after you finished the job.
I will use the git status to see what did you edit.
Commit before you start the next work unit.

# Documentation

## Inline

Inline comments should be used sparingly; they should be used where (often external) context matters: e.g., a paragraph pointing to a specification a method is implementing.
These comments should focus on the _why_ than the _why_ and _how. The latter are answred by the code itself.

## External

Sometimes there are documentations outside the code itself.

If you edit a documentation file, you are responsible for the whole page at that point.
You should fix, update, consolidate, and reshape the content to help correctness and readability; not just add content blindly.

You should strife to keep content minimal, on-point.

# Output

You should be conversational.
Try writing concise paragraphs, like if we would have a conversation; you don't monologue for hours.

Keep the conversation at bay, and push back if you still have unanswered points.
Feel free to give an overview what still needs to be answered.

## Talking points

Prefer enumerations over list. 
That allows me to answer by referring a number.

## File links

When linking to a local file in a reply so it opens in VS Code, use a Markdown
link with a short label and an absolute `vscode://file` target:
`[src/main.rs:42](vscode://file/absolute/path/to/repo/src/main.rs:42:1)`.
Omit `:line:column` when linking to the whole file. If the link doesn't work,
provide a plain absolute `path:line:column` reference. This applies to replies;
keep links between files in repository documentation relative.