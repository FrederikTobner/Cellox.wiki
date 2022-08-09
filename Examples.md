## Hello World:
```
print "Hello World";
```
## Create a counter:
```
fun makeCounter() 
{
  	var i = 0;
  	fun count() 
	{
    		return i = i + 1;
  	}
  	return count;
}

var counter = makeCounter();
print counter(); // "1".
print counter(); // "2"
```
## Print the first 10 Fibonacci Numbers:
```
fun fibonacci()
{
	var x = 0;
	var temp = 0;
	var b = 1;
	fun number()
	{
		temp = x;
		x = b;
		b = temp + x;
		return temp;
	}
	return number;
}

var fibo = fibonacci();
for (var j = 0; j < 10; j = j + 1) 
{
	print fibo();
}
```
## Class representing a Rectangle:
```
class Rectangle
{
	init(x, y)
	{
		this.x = x;
		this.y = y;
	}
	area()
	{
		return this.x * this.y * 0.5;
	}
}  
```
## Single Linked List
```
class Node
{
	init(value, nextNode)
	{
		this.value = value;
		this.nextNode = nextNode;
	}
}

class SingleLinkedList
{
	init()
	{
		this.head = null;
	}

	addLast(value)
	{
		if(this.head == null)
		{
			this.head = Node(value, null);
			return;
		}
		var current = this.head;
		while(current.nextNode != null)
		{
			current = current.nextNode;
		}
		current.nextNode = Node(value, null);
	}

	addFirst(value)
	{
		this.head = Node(value, this.head);
	}

	printList()
	{
		var current = this.head;
		while(current != null)
		{
			print current.value;
			current = current.nextNode;
		}
	}
}

var list = SingleLinkedList();
list.addFirst(5);
list.addFirst(10);
list.addFirst(15);
list.printList();
```
## Binary Search Tree
```
class Node
{
    init(value, left, right)
    {
        this.value = value;
        this.left = left;
        this.right = right;
    }
}
class BinarySearchTree 
{
    init() 
    {
        this.rootNode = null;
    }

    add(x) 
    {
        if(this.rootNode == null) 
        {
            this.rootNode = Node(x, null, null);
            return;
        }
        var node = this.rootNode;
        for(;;) 
        {
            if(node.value == x) 
            {
                return;
            }
            if(node.value > x) 
            {
                if(node.left == null)
                {
                    node.left = Node(x, null, null);
                    return;
                }
                node = node.left;            
            }
            else 
            {
                if(node.right == null) 
                {
                    node.right = Node(x, null, null);
                    return;
                }
                node = node.right;            
            }
        }
    }

    printFromNode(node) 
    {
        if(node != null) 
        {
            this.printFromNode(node.left);
            print node.value;
            this.printFromNode(node.right);
        }
    }

    printValues() 
    {
       this.printFromNode(this.rootNode);
    }
}

var bst = BinarySearchTree();
for(var i = 0;i < 10;i = i + 1)
{
    bst.add(random() % 100);
}
bst.printValues();
```