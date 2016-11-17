1. [Get Augury to Show the Routes](https://github.com/rangle/augury/blob/dev/README.md#supported-version):

    To view the router graph inject the Router in the application root component as shown below (it must be named router exactly).
    ```js
    export default class KitchenSink {
      constructor(private router: Router) {
      }
    }
    ```

2. When using Universal, disregard the error in node when lazy routes are requested and follow [this issue](https://github.com/angular/universal-starter/issues/175).

