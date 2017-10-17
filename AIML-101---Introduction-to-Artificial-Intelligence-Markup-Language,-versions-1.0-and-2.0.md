# Intro into AIML

AIML (Artificial Intelligence Markup Language) is a popular language used to create chatbots. Created by a team of individuals that included Dr. Richard Wallace, Thomas Ringate and others in the mid 1990's, it is a subset of XML (eXtensible Markup Language), and is used more or less as a database of input patterns/responses for an AIML interpreter (e.g. Program O) to draw upon to turn a user's inputs into relevant responses.  Typical AIML syntax consists of (optional) `<topic>` tags that contain `<category>` tags. Each of these `<category>` tags contain a `<pattern>` tag, an optional `<that>` tag and a `<template>` tag. Below is an example:

```
<aiml>
    <topic name="*">
        <category>
            <pattern>HELLO</pattern>
            <that>*</that>
            <template>Hi! How are you?</template>
        </category>
    </topic>
</aiml>
```

{More to come...}