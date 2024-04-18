# Lorem Ipsum
>"Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit..."
- Nam in sagittis arcu. Sed sed est tempus, bibendum erat sed, malesuada nunc. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos.
- Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Vivamus rutrum egestas sapien vel ultricies. Vestibulum nec imperdiet felis, sit amet finibus ipsum.
- Nulla sit amet purus sem. Fusce ornare, metus auctor laoreet pharetra, orci orci pharetra felis, in sollicitudin dolor leo vel massa. Vivamus placerat magna lacinia ante suscipit imperdiet. Nullam luctus tellus eu viverra mattis.

## Vestibulum gravida magna
>Nam in sagittis arcu. Sed sed est tempus, bibendum erat sed, malesuada nunc.
- Nam in sagittis arcu. 
- Sed sed est tempus, bibendum erat sed, malesuada nunc. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos.
- Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Vivamus rutrum egestas sapien vel ultricies. Vestibulum nec imperdiet felis, sit amet finibus ipsum.
- Nulla sit amet purus sem. Fusce ornare, metus auctor laoreet pharetra, orci orci pharetra felis, in sollicitudin dolor leo vel massa. Vivamus placerat magna lacinia ante suscipit imperdiet.
- Nullam luctus tellus eu viverra mattis.
````javascript
    import * as React from 'react'
    function OpenModal (){
         const [modal, setModal] = useState(false);
         return (
             <div onClick = { () => setModal(!modal) }>
                 { modal && <Modal/> }
             </div>
    }
````