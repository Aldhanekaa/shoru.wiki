Welcome to the Shoru wiki!

---

Our API is totally free, but unfortunately we haven't supported for GraphQL yet :( .

here is the route end point;

`content: application/json`

https://shoru.vercel.app/api/add

requires content
`url`: your url to be shorten

`name` (optional) : The custom name for the url

response: 
```ts
interface RespI {
     message: string;
     status: 'success' | 'error' | 'server-error';
     url?: string;
     name?: string; // your given name content 
}
```