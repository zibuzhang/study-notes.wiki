#### 组件绑定
1. 如果组件的render返回的是 true、false、null、undefined，界面不会展示该组件。如果要输出，需要转换成String
    > 注意：对数组长度的判断一定要写上 > 0，如果直接写.length &&的话，如果长度为0，界面会显示一个0，因为0虽然判断的时候为false，但它不是boolean
    ```jsx
    <!-- 下面几个输出结果都是空白 -->
    <div />
    <div></div>
    <div>{false}</div>
    <div>{null}</div>
    <div>{undefined}</div>
    <div>{true}</div>
    ```

#### 事件
1. 如果需要阻止默认DOM事件，在绑定的事件方法中，执行接受的事件参数event的preventDefault()
1. 如果事件需要接受参数，此时可以通过如下方法传递this：
    * 使用原生JS的闭包方式：绑定的时候直接写方法名
        ```jsx
        function ActionLink() { 
            function handleClick(e) {
                e.preventDefault(); 
                console.log('The link was clicked.'); 
            } 
            return ( <a href="#" onClick={handleClick}> Click me </a> ); 
        }
        ```
    * bind方式`（推荐）`：通过bind重新给组件类的方法赋值（下面的例子是单独提出来，把bind写在onClick的绑定里面也行）
        ```jsx
        class Toggle extends React.Component { 
            constructor(props) { 
                super(props); 
                this.state = {isToggleOn: true}; 
                // This binding is necessary to make `this` work in the callback
                this.handleClick = this.handleClick.bind(this); 
            } 
            handleClick() { 
                this.setState(prevState => ({ 
                    isToggleOn: !prevState.isToggleOn 
                })); 
            } 
            render() { 
                return ( 
                    <button onClick={this.handleClick}> 
                        {this.state.isToggleOn ? 'ON' : 'OFF'} 
                    </button> 
                ); 
            } 
        }
        ```
    * 将callback作为ES6属性定义：此方式需要安装babel的插件，且[用Object.defineProperty方式实现](https://babeljs.io/docs/plugins/transform-class-properties/)，如果使用create-react-app脚手架生成的，则会默认安装
	    ```jsx
        class Clickable extends React.Component { 
            handleClick = (e) => { 
                // 可以直接使用this
            }
            
            render() {
                return <div onClick={this.handleClick} />
            }
        }
        ```
	* 将callback作为ES6方法定义`（如果是非叶子节点，不建议使用此方式）`：使用这种写法，会导致组件每次render都会创建新的事件callback，如果有子组件，且当这个方法作为prop往子组件传递时，会导致子组件额外的re-render。原文：The problem with this syntax is that a different callback is created each time the LoggingButton renders. In most cases, this is fine. However, if this callback is passed as a prop to lower components, those components might do an extra re-rendering. 
        ```jsx
        class LoggingButton extends React.Component { 
            handleClick() { 
                console.log('this is:', this); 
            } 
            render() { 
                // This syntax ensures `this` is bound within handleClick 
                return ( <button onClick={(e) => this.handleClick(e)}> Click me </button> ); 
            } 
        }
        ```

#### 组件展示
1. 根据不同条件加载不同组件的方式：
    * 使用if语句进行判断，将要使用的组件赋给一个变量，render里加载这个变量
        ```jsx
        class LoginControl extends React.Component {
            constructor(props) {
                super(props);
                this.handleLoginClick = this.handleLoginClick.bind(this);
                this.handleLogoutClick = this.handleLogoutClick.bind(this);
                this.state = {isLoggedIn: false};
            }

            handleLoginClick() {
                this.setState({isLoggedIn: true});
            }

            handleLogoutClick() {
                this.setState({isLoggedIn: false});
            }

            render() {
                const isLoggedIn = this.state.isLoggedIn;

                let button = null;
                if (isLoggedIn) {
                    button = <LogoutButton onClick={this.handleLogoutClick} />;
                } else {
                    button = <LoginButton onClick={this.handleLoginClick} />;
                }

                return (
                    <div>
                        <Greeting isLoggedIn={isLoggedIn} />
                        {button}
                    </div>
                );
            }
        }

        ReactDOM.render(
            <LoginControl />,
            document.getElementById('root')
        );
        ```
    * 使用[&&](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Logical_Operators)连接符实现
        ```jsx
        function Mailbox(props) {
            const unreadMessages = props.unreadMessages;
            return (
                <div>
                <h1>Hello!</h1>
                {unreadMessages.length > 0 &&
                    <h2>
                    You have {unreadMessages.length} unread messages.
                    </h2>
                }
                </div>
            );
        }

        const messages = ['React', 'Re: React', 'Re:Re: React'];
        ReactDOM.render(
            <Mailbox unreadMessages={messages} />,
            document.getElementById('root')
        );
        ```
    * 使用三元运算符判断：
        ```jsx
        render() {
            const isLoggedIn = this.state.isLoggedIn;
            return (
                <div>
                {isLoggedIn ? (
                    <LogoutButton onClick={this.handleLogoutClick} />
                ) : (
                    <LoginButton onClick={this.handleLoginClick} />
                )}
                </div>
            );
        }
        ```
    * 利用Boolean、Null和undefined不展示特性，在子组件内判断：
        ```jsx
        if (!props.warn) {
            return null; // 返回Boolean、null或undefined都行
        }

        return (
            <div className="warning">
            Warning!
            </div>
        );
        ```
1. 列表组件
    * 使用map方法生成一个组件集合
    ```jsx
    const numbers = [1, 2, 3, 4, 5];
    ReactDOM.render(
        <ul>
            {
                numbers.map((number) =>
                    <li key={number.toString()}>{number}</li>
                )
            }
        </ul>,
        document.getElementById('root')
    );

    // 可以抽象一下，抽成一个子组件
    function NumberList(props) {
        const numbers = props.numbers;
        const listItems = numbers.map((number) =>
            <li key={number.toString()}>{number}</li>
        );
        return (
            <ul>{listItems}</ul>
        );
    }

    const numbers = [1, 2, 3, 4, 5];
    ReactDOM.render(
        <NumberList numbers={numbers} />,
        document.getElementById('root')
    );
    ```
    * 因为React通过key来识别哪一项发生了改变，所以列表组件必须提供key属性（属性值的类型为String），且key的值在数组中唯一。如果未提供，则React默认使用索引作为key
        > 如果数组的索引有可能发生变化（比如：增删元素），不建议使用index作为key，这可能会对性能产生负面影响，并可能导致组件状态问题 [原文](https://medium.com/@robinpokorny/index-as-a-key-is-an-anti-pattern-e0349aece318)
    * key不会作为props传递给子组件，如果想获取值，需要另外提供一个属性作为props传递

    * key应该设置在数组循环里（map方法），而不是在子组件里
    ```jsx
    function ListItem(props) {
        const value = props.value;
        return (
            // Wrong! There is no need to specify the key here:
            <li key={value.toString()}>{value}</li>
            // Correct! There is no need to specify the key here:
            <li>{props.value}</li>;
        );
    }

    function NumberList(props) {
        const numbers = props.numbers;
        const listItems = numbers.map((number) =>
            // Wrong! The key should have been specified here:
            <ListItem value={number} />
            // Correct! Key should be specified inside the array.
            <ListItem key={number.toString()} value={number} />
        );
        return (
            <ul>{listItems}</ul>
        );
    }

    const numbers = [1, 2, 3, 4, 5];
    ReactDOM.render(
        <NumberList numbers={numbers} />,
        document.getElementById('root')
    );
    ```
