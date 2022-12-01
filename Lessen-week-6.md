# Lessen

Code opschonen

`const buttons = document.querySelectorAll('button');`

`buttons.forEach(button => {`

`button.addEventListener('click', handleClick);`

`})`

`function handleClick(event) {`

`document.body.style.backgroundColor = event

`console.log(event.target.innerHTML);`

`}`