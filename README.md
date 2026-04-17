# JS-basics-iCreativez-intern-notes.
In JavaScript, `var`, `let`, and `const` all declare variables, but they differ in scope, hoisting, and reassignment rules: `var` is function-scoped and allows redeclaration, `let` is block-scoped and allows reassignment but not redeclaration, 
while `const` is block-scoped and cannot be reassigned after initialization. 

 Key Differences

| Feature            | `var`                              | `let`                              | `const`                            |
|--------------------|------------------------------------|------------------------------------|------------------------------------|
| Scope              | Function-scoped or globally scoped | Block-scoped (inside `{}`)         | Block-scoped (inside `{}`)         |
| Hoisting           | Hoisted to the top, initialized as `undefined` | Hoisted but not initialized (Temporal Dead Zone) | Hoisted but not initialized (Temporal Dead Zone) |
| Redeclaration      | Allowed in the same scope          | Not allowed in the same block       | Not allowed                        |
| Reassignment       | Allowed                           | Allowed                            | Not allowed (value is constant)    |
| Best Use Case      | Legacy code, avoid in modern JS    | Variables that change over time     | Constants or values that should never change |

Examples

javascript
// var example
var x = 10;
var x = 20; // redeclaration allowed
console.log(x); // 20

// let example
let y = 10;
y = 25; // reassignment allowed
// let y = 30; // ❌ redeclaration not allowed in same block
console.log(y); // 25

// const example
const z = 10;
// z = 20; // ❌ reassignment not allowed
console.log(z); // 10




Important Notes
- Hoisting behavior: `var` variables are hoisted and initialized as `undefined`, while `let` and `const` are hoisted but remain in the *Temporal Dead Zone* until declared, meaning accessing them before declaration throws an error.  [FreeCodecamp](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)  
- Block scope: `let` and `const` respect block boundaries (like inside `if` or `for`), whereas `var` ignores them and leaks into the enclosing function/global scope.  [GeeksForGeeks](https://www.geeksforgeeks.org/javascript/difference-between-var-let-and-const-keywords-in-javascript/)  
- Const with objects/arrays: `const` prevents reassignment of the variable itself, but the contents of objects or arrays declared with `const` can still be modified.

javascript
const arr = [1, 2, 3];
arr.push(4); // ✅ allowed
// arr = [5, 6]; 




Best Practices
- Avoid `var` in modern JavaScript—it often leads to bugs due to its function/global scope.  
- Use `let` for variables whose values will change.  
- Use `const` by default for values that should remain constant, which makes code safer and easier to reason about.  
