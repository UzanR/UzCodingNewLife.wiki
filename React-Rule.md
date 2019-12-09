### Attribute rule
1. class -> className
2. onclick -> onClick
### Component name must start by Capital letter
## 2 ways to create components
### By Javascript 
### ES6 class
<pre>
class UzComponent extends React.Component {
    constructor(props) {
        super(props);
    }

    render() {
        return (<div>Hello World</div>);
    }
};
</pre>

### Call Component
<pre>
    <UzComponent />
</pre>

### Render Component
<pre>
ReactDOM.render(<ComponentToRender />, targetNode)
</pre>

