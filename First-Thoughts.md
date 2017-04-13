``` TypeScript
declare let Rx:{
    Observable: typeof Observable
    Subject:typeof Subject
}
declare class Observable<T> {
    subscribe(subscriber: (value: T) => void): void
    next(value: T): void
    map<R>(project:(T)=>R):Observable<R>
    static combineLatest<R>(...observables:Observable<any>[]):Observable<R>
}

declare class Subject<T> extends Observable<T> {

}

class Input<T> extends Rx.Subject<T> {
    private _value: T
}

class Output<T> extends Rx.Subject<T> {
    private _currentValue: T
}

type MethodInputs = {
    [name:string]:any
}
type Inputs<MethodInputs> = {
    [name in keyof MethodInputs]:Input<MethodInputs[name]>
}

class Calculation<TInputs extends MethodInputs, TOutput> {

    result = new Output<TOutput>();

    constructor(
        private _inputs: Inputs<TInputs>,
        private _method: Method<TInputs, TOutput>
    ) {
        let inputNames: string[] = Object.keys(_inputs);
        Rx.Observable.combineLatest(
            ...inputNames.map(name => _inputs[name])
        ).map((inputValues: any[]) => {
            let results = {};
            inputValues.forEach((val, i) => {
                results[inputNames[i]] = val;
            })
            return results;
            }).subscribe((inputs: TInputs) => {
                this._method.execute(inputs).then(
                    val => this.result.next(val)
                );
            })
    }
}

abstract class Method<TInputs extends MethodInputs, TOutput> {
    constructor(private _params?: Input<any>) {
        //
    }
    abstract execute(inputs:TInputs):Promise<TOutput>
}

class AdditionMethod extends Method<{ a: number, b: number }, number> {
    execute({a, b}:{a:number, b:number}) {
        return Promise.resolve(a + b);
    }
}

let i1 = new Input<number>()
let i2 = new Input<number>();
let addM = new AdditionMethod();
let calc = new Calculation({ a: i1, b: i2 }, addM);
calc.result.subscribe((res)=>console.debug(res));

i1.next(1);
i2.next(2);
// prints '3'
i1.next(3);
// prints '4'
```