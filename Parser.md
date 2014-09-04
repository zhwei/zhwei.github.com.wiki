# 爬虫解析

+ 一个删除html标签的方法(Python3)

http://stackoverflow.com/questions/753052/strip-html-from-strings-in-python


```python

from html.parser import HTMLParser

class MLStripper(HTMLParser):
    def __init__(self):
        self.reset()
        self.fed = []
    def handle_data(self, d):
        self.fed.append(d)
    def get_data(self):
        return ''.join(self.fed)

def strip_tags(html):
    s = MLStripper()
    s.feed(html)
    return s.get_data()
```

或者

```python

import lxml.html
return (lxml.html.fromstring(job_title_text)).text_content()
```
