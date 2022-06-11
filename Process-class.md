Processes are instances of the Process class definition that are used to assign attributes to a process and keep track of things that are "running". It allows the system and the user the ability to manage and kill processes as needed.

```javascript
class Process {
    constructor( name: string, type: string 'app|applet|demon', interval: setInterval() ) {}
    attach( selector: string ) {}
    kill() {}
    log( message: string, type: string 'info|warn|error|success', object: any ) {}
}
```