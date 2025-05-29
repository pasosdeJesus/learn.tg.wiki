We started in the branch react

We used dynamic routing, there are 3 views that must be converted:

* Main page
* Introduction to a course (e.g es/una-relacion-con-Jesus)
* Content of a guide (e.g es/una-relacion-con-Jesus/guia1)

We started with conten of a guide

`app/[lang]/[pathPrefix]/[pathSuffix]/page.tsx`

* we started with the example of https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes
* In order to use `useState` we had to declare it as a client component with 'use client' at the beginning
* To follow rules of hook component we had to put `const { lang, pathPrefix, pathSuffix} = await params` after
  `useState` and `useEffect`.

No syntax errors but at runtime:

```
main-app.js?v=1747151215594:160 <Course> is an async Client Component. Only Server Components can be async at the moment. This error is often caused by accidentally adding 'use client' to a module that was originally written for the server.
main-app.js?v=1747151215594:160 A component was suspended by an uncached promise. Creating promises inside a Client Component or hook is not yet supported, except via a Suspense-compatible library or framework.
```

So dynamic routing requires a server component while useState requires a client component.

We found as possible solution using parameters, as the following example that worked shows:
```tsx
"use client"                                                                                                                                                    
                                                                                                                                                                
import {use, useState} from "react"                                                                                                                             
                                                                                                                                                                
type PageProps = {                                                                                                                                              
    params: Promise<{·                                                                                                                                          
      lang: string,                                                                                                                                             
      pathPrefix: string,                                                                                                                                       
    }>;                                                                                                                                                         
};                                                                                                                                                              
                                                                                                                                                                
export default function Page({ params }: PageProps) {                                                                                                           
  const [ counter, setCounter ] = useState(0)                                                                                                                   
                                                                                                                                                                
  const parameters = use(params);                                                                                                                               
  const { lang, pathPrefix } = parameters;                                                                                                                      
                                                                                                                                                                
  const handleClick = () => {                                                                                                                                   
    setCounter(counter + 1);                                                                                                                                    
  };                                                                                                                                                            
                                 
                                                                                                                                                               
  return (                                                                                                                                                      
    <div>                                                                                                                                                       
      <p>Lang: {lang}</p>                                                                                                                                       
      <p>pathPrefix: {pathPrefix}</p>                                                                                                                           
      <p>counter: {counter}</p>                                                                                                                                 
      <button onClick={handleClick}>Increment</button>                                                                                                          
    </div>                                                                                                                                                      
  )                                                                                                                                                             
}         
```

* Move the style to the stylesheet
* The script must be inside the functional component
* In the body of the function:
  * Put together at the beginning of the function all the state initialization as well as useEffect(s)
  * useEffect with an empty list will run only once at the beginning.
  * Replace `const stateVar = ref(ini)` with `const [stateVar, setStateVar] = useState(ini)`
  * Replace `stateVar.value = newVal` with `setStateVar(newVal)`
  * In Vue once you change a state variable immediatly you can use it and it will have the new value, in React is not like that, change `setStateVar(expr); other_function(stateVar)`  for `let newVal=expr; setStateVar(expr); other_function(expr)`

* Transform the template putting as `return` of the functional component and replacing:
  * `<template v-if="cond">...</template>` to `{ cond && ... }`
  * `<template v-for="curso in cursosj" :key="curso.id"> ...</template>` to `{cursosj.map((curso) => (...))}
  * `<tag v-bin:attr="state_var">` to `<tag attr={state-var}>`
  * `<tag class="classes">` to `<tag className="classes">`
  * `<div v-html="rawHtml">` to `<div dangerouslySetInnerHTML={{ htmlSummary }}`
  * `<button  @click='func'>` to `<button onClick={func}>`