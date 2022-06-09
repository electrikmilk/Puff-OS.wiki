Processes are instances of the Process class definition that are used to assign attributes to a process and keep track of things that are "running". It allows the system and the user the ability to manage and kill processes as needed.

```javascript
class Process {
    constructor(name, type, interval) {}
    attach(selector) {}
    kill() {}
    log(message, type, object) {}
}
```