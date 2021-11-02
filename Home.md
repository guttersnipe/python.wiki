import requests
 
data = {
'Account':"System",
'Password':"4a7d1ed414474e4033ac29ccb8653d9ba"
}
headers={'Content-Type':'text/html;charset=utf-8'}#如果请求头为'Content-Type':'application/json;charset=utf-8'须加上headers，或把data=data改成json=data
s = requests.session() r=s.post(url='http://10.10.134.86:8083/Login/CheckLogin',data=data,headers=headers) print (r.text)
　　