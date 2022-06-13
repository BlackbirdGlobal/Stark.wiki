### Linked list

Linked list with 2 references on each node, for previous and next element. Use it in cases when you need to store huge amount of data and you need only iterate it with enumerator/foreach/linq. Referencing by index will perform worse that default array list. Implements IList interface.

## Sample usage

Pretty much the same as default List class. Ling is available as well.

    var lst = new LinkedList<int>();
    lst.Add(123);

    foreach(int a in lst)
    {
        Console.WriteLine(a);
    }

    lst.Remove(123);

### Tree Dictionary

It's a dictionary abstraction to use all trees that implemented in package as abstraction. Each tree might have different performance.
Linq is supported as well.

## Sample usage

    var dic = new TreeDictionary<string, int>(new RbTree<string, int>());
    dic.Add("Marco", 123);
    Console.WriteLine(dic["Marco"]);

Output: 123
