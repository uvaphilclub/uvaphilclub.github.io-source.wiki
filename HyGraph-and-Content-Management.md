HyGraph tutorial

# Overview 
Content that changes each semester is queried from HyGraph instead of being hard coded into a page. The previous webmaster will add you to the HyGraph project where you will be able to add new content. 

# How is content queried?
First a useState hook is created to store the fetched data.
```js
const [currentEvents, setCurrentEvents] = useState([]);
const [currentSemester, setCurrentSemester] = useState('');
```

Then a useEffect hook fetches the data from HyGraph's endpoint

```js
useEffect(() => {
        fetch('https://us-east-1-shared-usea1-02.cdn.hygraph.com/content/clx2dm8fq00r407v12j32u6sq/master', {
            method: 'POST', 
            headers: {
                'Content-Type': 'application/json',
            },
```
In the body, you build the query with graphQL
```js
            body: JSON.stringify({
                query: `
                {
                    currentEvents(orderBy: date_ASC) {
                        displayDate
                        meetingTitle
                        location
                        subtitle
                        guestSpeaker
                    }
                    currentSemester(where: {id: "clx48yk9u2ny007le70vazgmo"}){
                        semester
                    }
                }`
            })
        })
```
Finally the fetched data is put into the useState variables.
```js
    .then(response => response.json())
    .then(data => {
        if (data && data.data && data.data.currentEvents){
            setCurrentEvents(data.data.currentEvents); 
        }
        if (data.data.currentSemester) {
            setCurrentSemester(data.data.currentSemester.semester);
        } 
        else {
            console.error("Unexpected response format:", data);
        }
    })
    .catch(error => {
    console.error("Error fetching data:", error);
    });
    }, []);
```
# How is queried content displayed? 
Within the jsx, you can use the useState values, such as with a mapping like this. Each 'place' where data appears is its own component which takes the necessary data and then renders it.
```js
  {currentEvents.map((event,index)=>(
                    <StickyNote key={index} event={event}/>
                ))}
```