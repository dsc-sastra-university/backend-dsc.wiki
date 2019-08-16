## Documentation for the Backend Server

### dscsastra.herokuapp.com


### **GET**                      /                          
Returns the Server Date time as a Js Date time object
```
{
    time:"2019-06-16 Sunday 21:27:51 +05:30 UTC"
}
```
---

### **GET**                     /images/{id}               
Returns the Image for the given id

---

### **GET**                       /members                       
Return List of All Members
```
{
    {
        "Id": "1",
        "Team": "ml",
        "Name": "Sivaneshwar P",
        "Branch": "ICT",
        "Links": "link1#link2#link3"
    },
    {
        "Id": "2",
        "Team": "web",
        "Name": "Srivathsan",
        "Branch": "ICT",
        "Links": "link1#link2#link3"
    },
...
}
```
___
### **GET**                       /members/{id}                      
Returns Details of Particular Member
```
{
    "Id": "14",
    "Team": "web",
    "Name": "Srivathsan",
    "Branch": "ICT",
    "Links": ""
}
```
___
### **GET**                        /events
Returns List of All Events
```
[
    {
        "Name": "GCP Study Jam - Career Readiness Program",
        "Desc": "Venue: Tifac Core III Floor.Wanna become a cloud platform engineer? Here is the first step to become one! Exclusively sponsered by Google",
        "Speakers": "Google Cloud Facilitators - Krunal and Nidhi",
        "Date": "09-08-2019"
    },
    {
        "Name": "Machine Learning Workshop",
        "Desc": "Venue: VV Auditorium.Ever wondered will we ever use the concepts studied in Maths? Join Us for the workshop",
        "Speakers": "Vishal Anjeneyulu",
        "Date": "31-03-2019"
    }
]
```
---
### **POST**                           /contact
Post Contact Us Form Data. Accepts json of the form:
```
{
	"email":"anotheronebitesthedust@gmail.com",
	"phone":"42069",
	"message":"Who Wants to live forever?"
} 
```
And Returns:
```
{
    "Status": "Success/Error",
    "Text": ""
}
```
