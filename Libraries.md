# Libraries

rhox is just a feature enabler for simpler scripting, it does nothing by itself.
But which libraries DO useful things for you, especially with stuff like rhox-native for com integration?

## Com-Libraries
rhox-native makes it really simple to use most com-apis on windows. Its only hindering factor is the completely lack of autocompletion or good debugging.

* MS-Office: An obvious choice (and used in all of the examples) is the com-api of ms-office. Its documently througly on the microsoft pages and allows it to write 'better' VBA-Macros simply by using nearly the same syntax but in a more powerful language with all of the power of the jvm-libraries on top!
* [AutoIt](https://www.autoitscript.com/site/): This simple library is mostly known for its script language. However, it also has AutoITX, a Com-Interface which includes nearly the same functions to be used in other lanuages. Like, say, nashorn with rhox! This might be one of the most powerful ways for windows automation, as you can completely forget about the autoit language and just fokus on its very useful functions.

## Web Libraries
I was thinking about using [selenium webdriver](http://www.seleniumhq.org/projects/webdriver/) not for testing but for browser control. I do not know yet if this is a good idea, because i have not investigated in this yet.