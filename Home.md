Welcome to the Python2016-2017 wiki!
import urllib.request  # импортируем модуль 
req = urllib.request.Request('https://yandex.ru/pogoda/moscow')
with urllib.request.urlopen(req) as response:
   html = response.read().decode('utf-8')
url = 'https://yandex.ru/pogoda/moscow'
user_agent = 'Mozilla/5.0 (Windows NT 6.1; Win64; x64)'  

req = urllib.request.Request('https://yandex.ru/pogoda/moscow', headers={'User-Agent':user_agent})  


with urllib.request.urlopen(req) as response:
   html = response.read().decode('utf-8')
import re
regPostTitle = re.compile('<span class="current-weather__comment">.*?</span><div class="current-weather__thermometer current-weather__thermometer_type_now">.*?</div></span>', flags=re.U | re.DOTALL)
titles = regPostTitle.findall(html)

new_titles = []
regTag = re.compile('<.*?>', flags=re.U | re.DOTALL)
regSpace = re.compile('\s{2,}', flags=re.U | re.DOTALL)
for t in titles:
    clean_t = regSpace.sub("", t)
    clean_t = regTag.sub(" ", clean_t)
    new_titles.append(clean_t)
for t in new_titles:
    print(t.replace("class=current-weather__comment", " "))
