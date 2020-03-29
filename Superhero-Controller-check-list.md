# post
### success
* any correct data
* caps strings
### testcase example  
**given:**  
hero'sdata  
{  
  "birthDate": "2008-01-09",  
  "city": "New York",  
  "fullName": "Iron Man",  
  "gender": "M",  
  "mainSkill": "Warior",  
  "phone": "+12121234567"  
}  
**when:**  
send post request  
**then:**  
recive response code 200 and body with hero's data pls id  
**and**  
**when:** 
send get request with id from response  
**then:**  
recieve response code 200 and body with hero's data

### fail
* fullName -- no, empty, big
* city -- no, empty, big
* ender -- no, empty, big, incorrect
* birthdata -- no, empty, big, incorrect, otherformat
* mainSkill -- no, empty, big
* fone--no, em[ty, big, incorrect
* bad json
### testcase
given:
hero'sdata
when:
send post request
then:
recive response code 200 and body with hero's data pls id
and
when:
send get request with id from response
then:
recieve response code 200 and body with hero's data

## perfomance
100, 1000... heroes
time for posting first andlast

## other
id filed
additional field

# get
# pu
# delete
# getall

[Bug list](https://github.com/NikeEighty/test1/wiki/Superhero-Controller-bugs)