---
title: " ¿Qué son las entradas o inputs controlados o no controlados en React.js"
subtitle: "Hacer formularios en React.js es una de esas cosas que puede resultar un poco molesto"
cover_local: "../../assets/images/e16d59ad-4c11-4ca0-8bfc-5a9d147c6c2e.jpeg"
textColor: "white"
status: "published"
date: "2020-10-19T16:36:30+00:00"
tags: ["react","controlled inputs","uncontrolled inputs"]
canonical: ""

---

Esta lección habla más sobre **cómo trabaar con inputs en react** que sobre **qué es un input controlado**. Es mejor explicar las razones por la cual lo necesitamos y por qué los **inputs controlados** se consideran como el mejor enfoque en las aplicaciones React.js.

## Inputs en Vanilla.js simple Javascript

Si quieres recuperar el valor de un input en Javascript/HTML simple, puedes hacer algo así:

```jsx

// Asumiendo que tu input tiene el ID=first_name:
<input type="text id="first_name" /> 

// Con Javascript puedes usar:
const value = document.querySelector('#first_name').value;
```

Pero en React la solución no es tan simple; La única forma de mantener datos que pueden cambiar con el tiempo dentro de componentes react es usando el famoso `state`.

## Qué es un Input controlado

Un input controlado es solo otro input con la única diferencia de que el valor de éste está sincronizado con el componente estado (`state`), algo así: 

```jsx
const AnyComponent = () => {
    const [inputValue, setInputValue ] = useState('');
    
    return <input type="text" onChange={e => setInputValue(e.target.value)} value={inputValue} />
}
```

Cuando usas la propiedad del input `onChange`junto con la propiedad `value` estas básicamente forzando a que el valor de la entrada esté completamente sincronizado en dos sentidos con la variable de estado `inputValue`.

1. Si se llama a la función onChange => inputValue.
2. Si la variable `inputValue` se actualiza => el input también cambia su valor. 

## Why use controlled inputs?

A controlled is not the only way to access and/or update the value of an input, you can also use the `useRef` hook and try to manipulate the input the traditional way, using DOM, but long term, it will end up being more complicated and harder to maintain that controlled inputs.

Also, a controlled input gives you many additional benefits like immediate access to the input value for validations, an instant update of the input, etc.

## Validating Inputs in React with controlled inputs

Once your controlled input is ready, the validations are simple because now you have the `inputValue` variable at your disposal; for example, if you want to validate that the input is not empty when a button is clicked, you can do something like this:


```jsx
const AnyComponent = () => {
    const [inputValue, setInputValue ] = useState('');
    
    const validateInput = () => {
      if(inputValue === "") alert("The input cannot be empty"));
    }
    return <div>
        <input type="text" onChange={e => setInputValue(e.target.value)} value={inputValue} />
        <button onClick={validateInput}
    </div>;
}
```

You can see a live example here:

<iframe width="100%" height="300" src="//jsfiddle.net/BreatheCode/yjcwozed/embedded/js,result/dark/" allowfullscreen="allowfullscreen" allowpaymentrequest frameborder="0"></iframe>

[Click to expand](https://jsfiddle.net/BreatheCode/yjcwozed/)
