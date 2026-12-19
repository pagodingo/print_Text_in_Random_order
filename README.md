# print_Text_in_Random_order
Educational Javascript algo to print text (characters) out of order

<img src='./Screencast From 2026-12-19 00-26-00.gif'></img>

```js
// helper function to pause before printing each character
var sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
        
 async function r(str){

    // an array of numbers 0 through string.length... [0,1,2...str.length] forms the basis of random indexes we can select from within any given string.
    var indexes = Array.from(Array(str.length).keys())

    // final return value / string
    var shuffled_string = [] 
        
    // loop until we've reached the character length of the given string of text.
    while (indexes.length >= 1) {

    // clear the console before reprinting the string each iteration... this creates the "text growing" effect
    console.clear();


        // alternative visual effect: if you want to print from the end of the string in reverse, un-comment this line below -- V 
        // let randomIndex = indexes.length - 1

        // generate a random number between 0 and number of characters left un-printed.
        let randomIndex = Math.floor(Math.random() * indexes.length);  
        
        // this is line gets the actual character at the correct index from the original string
        let charIndex = indexes[randomIndex] 

        // place the randomly selected character at the corresponding index of our final return value / string
        shuffled_string[charIndex] =  str[charIndex]
   

        // return the array joined as a string on no spaces.
        console.log(shuffled_string.join(''))

        // remove the index that's been used (out of order).
        indexes.splice(randomIndex,1)

        // wait for 5 milliseconds, then continue.
        await sleep(5)
    }
}

r(`




██████╗  █████╗ ██████╗  ██████╗██╗  ██╗██╗█  ███████╗
██╔══██╗██╔══██╗██╔══██╗██╔════╝██║  ██║██║   ██╔════╝
██║  ██║███████║██████╔╝██║     ███████║██║   ███████╗
██║  ██║██╔══██║██╔══██╗██║     ██╔══██║██║   ╚════██║
██████╔╝██║  ██║██║  ██║╚██████╗██║  ██║██║   ███████║
╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝╚═╝   ╚══════╝






`)




```
