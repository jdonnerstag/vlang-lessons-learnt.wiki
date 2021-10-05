I looked at V's code and didn't see anything suspicous. I even did some test_..() with the functions used, and nothing weird happened. I really had no clue what was happening and reverted to the idea that it must be how CMD, PS, bash etc treat the command line and found a number of enlightning blogs. 

http://www.windowsinspired.com/understanding-the-command-line-string-and-arguments-received-by-a-windows-program/
This first one is great in explaining how CMD works, and double quotes: "Double quote characters in a command line string have no relation to the boundaries between arguments and do not necessarily enclose arguments. Each individual double quote character by itself acts simply as a switch to enable or disable the recognition of space as a divider between arguments.". Which is why  `echo '"a"'` is the same as `echo 'a'` and the same as `echo "'a'"` in CMD.

PS handles single and double quote slightly different, and especially escaping is different.
https://www.yellowbrick.com/docs/5.2/bulk_loading/ybload_escape_quotes_windows.html
https://stackoverflow.com/questions/19862232/escaping-quotes-in-powershell-exe-via-command-prompt
https://stackoverflow.com/questions/6714165/powershell-stripping-double-quotes-from-command-line-arguments

I guess you can close this issue.