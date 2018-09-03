I find that organizing modules in strict levels of dependency works very well for any kind of project, but especially Backbone projects. Each level may only depend on modules from the same level and from earlier levels.

 1. External libraries like Backbone, machina and of course backbone-machina.
 2. *Core modules* with fundamentals for you entire application. For example algorithms that you will be using everywhere or a customized subclass of `Backbone.View` that you will use as the base class for all of your views.
 3. *Unit modules*, each defining a single subclass of `Backbone.Model`, `.Collection`, `.View`, `.Router` or `BackboneFsm`. These are the reusable building blocks of your application, for example `ShopRouter` or `AuthenticationFsm`.
 4. *Globals*, global singleton instances of classes. For example, you may have a single instance of your `NavBarView` or your `AuthenticationFsm` which you keep around during the entire run of your application.
 5. *Aspect modules* where global instances get to know about each other. In these modules, you bind methods of global instances to events emitted by other global instances. More on this below.
 6. The main module, the entry point of your application. In here, you do some preparations and import the aspect modules for their side effects.

Core modules and unit modules contain most of the logic and are the subject of your unittests. You can keep your unit modules simple, because they need to know very little about your application. A unit module only needs to import another unit module, if a method of the class of the importing module instantiates the class of the imported module. This makes testing easy.

The globals, aspects and main module consist mostly of glue code and are the subject of your functional tests (or end-to-end tests). You can group the event bindings in the aspect modules by one topic per module, for example a module with authentication-related bindings and one with shopping-related bindings. This way, aspect modules correspond to (groups of) the scenarios that you are implementing.

`BackboneFsm` fits perfectly in this system. Make a unit class of `BackboneFsm` for every type of contextual state that you want to track, just like you make a unit class of `Backbone.Model` for each type of data that you want to track.

```js
// units/authentication-fsm.js
import BackboneFsm from 'backbone-machina';

export default const AuthenticationFsm = BackboneFsm.extend({
    initialState: 'unauthenticated',
    states: {
        unauthenticated: {...},
        authenticated: {...},
    },
});
```

If you intend to make hierarchical FSMs, keep the constituent FSM classes (parent, children, etcetera) in separate unit modules. Compose your hierarchical FSMs when creating the global instances, using machina's deep extending feature:

```js
// global/authentication-fsm.js
import AuthenticationFsm from '../units/authentication-fsm.js';
import loggedInFsm from './logged-in-fsm.js';
import loggedOutFsm from './logged-out-fsm.js';

const authenticationFsm = new AuthenticationFsm({
    states: {
        // this gets merged with what was already in AuthenticationFsm.states
        authenticated: {
            _child: loggedInFsm,
        },
        unauthenticated: {
            _child: loggedOutFsm,
        },
    },
});
```

Aspect modules are the place where your application starts to come together. You get a lot of this:

```js
accountMenuView.listenTo(accountModel, 'login:success', accountMenuView.showAvatar);
authenticationFsm.listenTo(accountModel, 'login:success', authenticationFsm.handle);
navBarView.listenTo(authenticationFsm, 'exit:authenticated', navBarView.hidePrivileged);
// and so on
```

Basically, you are drawing a lot of simple cause-effect connections. You can organize your bindings by topic to make them easier to find and it is easy to test. After all, suppose that you want global `a` to do `x` when global `b` emits event `y`, but your functional test shows this isn't happening. From your unittests, you already know that classes `A` and `B` behave the way they should, so you must be missing a binding in an aspect module.

If you follow this recipe, you will find that routers and FSMs can be logic-free most of the time. Most routers can look like this:

```js
class SomeRouter extends Backbone.Router {}
SomeRouter.prototype.routes = {
    'some(/path)': 'route1',
    'some/other/path': 'route2',
};
```

and we don't need to define `.route1` or `.route2` methods on `SomeRouter` because we will create a global `someRouter` instance and bind to its `route:route1` and `route:route2` events. Similarly, we can write most FSMs like this:

```js
const SomeFsm = BackboneFsm.extend({
    initialState: 'unitialized',
    states: {
        unitialized: {
            start: 'running',
        },
        running: {
            reset: 'unitialized',
            stop: 'finished',
        },
        finished: {
            reset: 'unitialized',
        },
    },
});
```

notice how we just wrote a mapping from inputs to new states, without using a function or `_onEnter` anywhere. We don't need to do that because we will create a global `someFsm` instance and bind to its `enter:running`, `exit:running` etcetera events.
