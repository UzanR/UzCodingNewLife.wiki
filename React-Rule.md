
***
### Attribute rule
1. class -> className
2. onclick -> onClick
### Component name must start by Capital letter
## 2 ways to create components
### Stateless Functional Component
<pre>
const DemoComponent = function() {
    return (
        <div className='customClass' />
    );
};
</pre>
or
<pre>
const List = (props) => {
  return <p>{}</p>
};
</pre>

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

`gggggggggggg`