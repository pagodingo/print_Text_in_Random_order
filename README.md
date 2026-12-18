# print_Text_in_Random_order
Educational Javascript algo to print text in random order



```js
// helper function to pause before printing each character
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
        
 async function r(str){

    // a shadow array of numbers 0 through string.length... [0,1,2...str.length]
    var indexes = Array.from(Array(str.length).keys())

    // final return value / string
    var shuffled_string = [] 
        
    // loop for the character length of the text
    while (indexes.length >= 1) {

    // clear the console before reprinting... this creates the visual "growth" effect
    console.clear();


        // OPTIONAL TEXT EFFECT: if you want to print from the end of the string in reverse uncomment this line below -- V 
        // let randomIndex = indexes.length - 1

        // generate a random number between 1 and number of characters left un-printed.
        let randomIndex = Math.floor(Math.random() * indexes.length);  
        
        // this is line gets the actual character at the correct index from the original string
        let charIndex = indexes[randomIndex] 

        // place the randomly selected character at the corresponding index of our final return value / string
        shuffled_string[charIndex] =  str[charIndex]
   

        // return the array joined as a string on no spaces.
        console.log(shuffled_string.join(''))

        // remove the character that's been used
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
