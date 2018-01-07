Welcome to the Web-App-with-React wiki!

Each component has several "lifecyle methods" that you can override to run code at particulars times in process.
1. Methods prefixed with **will** are called right before something happens &
2. Methods prefixed with **did** are called right after something happens.

**Initial Render** (called only once)
1. Get Props
2. Get State
3. componentWillMount
4. render
5. componentDidMount

**State Change** (called every time when state changed)
1. shouldComponentUpdate
2. componentWillUpdate
3. render
4. componentDidupdate

**Props Change**
1. componentWillReceiveProps
2. shouldComponentUpdate
3. componentWillUpdate
4. render
5. componentDidUpdate

**Unmount**
1. componentWillUnmount