![](https://fastapi.tiangolo.com/img/logo-margin/logo-teal.png)
### Fast API is a modern, fast (high-performance), web framework for building APIs with Python 3.8+ based on standard Python type hints.

### The key features are:
* Fast
* Easy to use 
* Short
* Fast to code
### This is used to communicate with the front end via postman: especially when you are focused on the back-end development using Python programming language.
How? Ensure you meet the following requirements:
* Python 3.8+ [Python download page] (https://www.python.org/downloads/)
* Postman [Postman](https://www.postman.com/downloads/)
* Python IDE depending on your preference
[VS code] (https://code.visualstudio.com/Download); [free online codebase: Google Colab](https://colab.research.google.com/)
first step is to install the API through your terminal.



## Installation:
`pip install fastapi` 
and `pip install postman`  
(for VS code IDE)
or 
add `!` in the pip install package(for Colab notebook)
then enter;
`pip install "uvicorn[standard]"`
## Example
# Create a file; `main.py `with:

`from fastapi import FastAPI `
`app = FastAPI()`





`from typing import Union`

`from fastapi import FastAPI`
`from pydantic import BaseModel`

`app = FastAPI()`


`class Item(BaseModel):`
    `name: str`
    `price: float`
    `is_offer: Union[bool, None] = None`


`@app.get("/")`
`def read_root():`
    `return {"Hello": "World"}`


`@app.get("/items/{item_id}")`
`def read_item(item_id: int, q: Union[str, None] = None):`
    `return {"item_id": item_id, "q": q}`


`@app.put("/items/{item_id}")`
`def update_item(item_id: int, item: Item):`
    `return {"item_name": item.name, "item_id": item_id}`



