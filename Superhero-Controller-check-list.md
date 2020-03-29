# post
### success
* any correct data
* caps strings
### testcase example  
**scenario:** As sperheroes major I want add new superhero  
**given:**  
hero'sdata json  
**when:**  
send post request  
**then:**  
recive response code 200  
and  
respons body contains hero's data  
and  
response body contains hero's id  

### fail
* fullName -- no, empty, big
* city -- no, empty, big
* ender -- no, empty, big, incorrect
* birthdata -- no, empty, big, incorrect, otherformat
* mainSkill -- no, empty, big
* fone--no, em[ty, big, incorrect
* bad json
### testcase example  
**scenario:** As sperheroes major I want recive error when try to add new superhero, but data does not contain fullName parameter  
given:  
hero'sdata  
when:  
send post request  
then:  
recive response code 403  
and  
response body message is Incorrectrequestdata  
and  
response body code is BAD_REQEST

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