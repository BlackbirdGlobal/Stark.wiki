_namespace: Blackbird.Stark.Math_

This class created for cases when you need to implement GetHashCode method.

## Hash.CalculateForObject
* obj - object to calculate hash for
* seed - initial value
* offset - offset value for each containing hash value

This function may be used to calculate hash for object.
If object is a primitive then GetHashCode is called.
If object is an array then sum of hashes of elements is used.
If object is a class then sum of hashes of it's members used.
The formula is - `h(obj) = seed + offset * h(x1) + offset * h(x2) + ... + offset * h(xn) mod int.MaxValue`
where `x1 ... xn` is members of obj
The function is recursive, so avoid to use it with circular references.
Use of non-default seed and offset value is recommended to randomize output.


### Sample usage

    public override int GetHashcode()   
    {  
        return Hash.CalculateForObject(this, 5, 3);  
    } 