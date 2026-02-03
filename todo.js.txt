let todo = [];
let request = prompt("Enter your request (add, list, delete, quit)");

while (true) {
    if (request === "quit") {
        console.log("Quitting the app");
        break;
    } 
    else if (request === "list") {
        console.log("--------- TODO LIST ---------");
        for (let i = 0; i < todo.length; i++) {
            console.log(`${i}: ${todo[i]}`);
        }
        console.log("-----------------------------");
    } 
    else if (request === "add") {
        let task = prompt("Enter your task");
        todo.push(task);
        console.log(`Added task: ${task}`);
    } 
    else if (request === "delete") {
        let index = Number(prompt("Enter index of task to delete"));

        if (index >= 0 && index < todo.length) {
            let deleted = todo.splice(index, 1);
            console.log(`Deleted task: ${deleted}`);
        } else {
            console.log("Invalid index");
        }
    } 
    else {
        console.log("Unknown request");
    }

    request = prompt("Enter your request (add, list, delete, quit)");
}