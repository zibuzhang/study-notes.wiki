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
