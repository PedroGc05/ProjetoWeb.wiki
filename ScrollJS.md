```javascript

function scrollTo(element) {
    document.querySelector(element).scrollIntoView({ behavior: "smooth" });
}

document.querySelector("#goToUp").addEventListener("click", function(evnt) {
    evnt.preventDefault();

    scrollTo("body");

    console.log("go to up");
});