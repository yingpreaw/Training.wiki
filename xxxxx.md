import requests
from bs4 import BeautifulSoup
[งานนำเสนอ1.pptx](https://github.com/yingpreaw/Training/files/14292040/1.pptx)


# URL ของหน้า Wikipedia แฟนฉัน
url = "https://th.wikipedia.org/wiki/แฟนฉัน"

# ดึงข้อมูลจาก URL
response = requests.get(url)
soup = BeautifulSoup(response.content, "html.parser")

# ตัวอย่างการค้นหาและดึงข้อมูลรายชื่อนักแสดง
actors_section = soup.find("span", {"id": "นักแสดงนำ"})
if actors_section:
    actors_list = actors_section.find_next("ul")
    if actors_list:
        for actor in actors_list.find_all("li"):
            print(actor.text.strip())
else:
    print("ไม่พบข้อมูลรายชื่อนักแสดง")
