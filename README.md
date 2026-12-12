# ADV-C-EXP-16-TO-20
# EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.

## Aim:

To write a C program to search a given element in the given linked list.

## Algorithm:

Define the structure for a node in a linked list.

Define the search function to find a specific character in the linked list.

Initialize the head of the linked list as needed.

Call the search function and perform other linked list operations as needed.

## Program:
```
struct Node{
    int data; 
    struct Node *next;
}*head;

void search(int data)
{
 
 struct Node*temp=head;
 int flag=0;
 int i=0;
 while(temp->data!=data)
 {
     i++;
     if(temp->next!=NULL)
     temp=temp->next;
     else break;
     
 }
 if(temp->data==data)
 {
     printf("item %d found at location %d",data,i+1);
     flag=1;
 }
 if(flag==0)
 {
     printf("Item not found");
 }
 
}
```
## Output:
<img width="772" height="528" alt="image" src="https://github.com/user-attachments/assets/44f54d38-a87a-4c28-9c87-3ff8b1efaaef" />

## Result:

Thus, the program to search a given element in the given linked list is verified successfully.

# EXP NO:17 PROGRAM TO INSERT A NODE IN A LINKED LIST.

## Aim:

To write a C program to insert a node in a linked list.

## Algorithm:

Define the structure for a node in a linked list

Define the insert function to insert a new node with character data at the end of the linked list.

Initialize the head of the linked list as needed.

Call the insert function and perform other linked list operations as needed.

## Program:
```
struct Node{
    int data; 
    struct Node *next;
}*head;


void insert(int data)
{
    struct Node* n=(struct Node*)malloc(sizeof(struct Node));
    struct Node* temp=head;
    n->data=data;
    n->next=NULL;
    if(head==NULL){
        
        head=n;
    }else{
        while(temp->next!=NULL){
            temp=temp->next;
        }
        temp->next=n;
        
    }
}
```

## Output:
<img width="371" height="527" alt="image" src="https://github.com/user-attachments/assets/bfc42787-2993-4272-86c0-e315a690edda" />

## Result:

Thus, the program to insert a node in a linked list is verified successfully.

# EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST

## Aim:

To write a C program to traverse a doubly linked list.

## Algorithm:

Initialize a temporary pointer (temp) to the head of the list.

Use a while loop to traverse the list until the end (temp == NULL) is reached.

Inside the loop, print the data of the current node.

Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).

## Program:

```
struct Node
{
    struct Node *prev;
    struct Node *next;
    int data;
}*head;

void display()
{
    struct Node* temp=head;
    while(temp!=NULL)
    {
        printf("%d\n",temp->data);
        temp=temp->next;
    }
    
}
```

## Output:
<img width="408" height="488" alt="image" src="https://github.com/user-attachments/assets/7f328dc1-66cc-472f-852b-a8ea4c8e7e24" />

## Result:

Thus, the program to traverse a doubly linked list is verified successfully.

# EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST
## Aim:

To write a C program to insert an element in doubly linked list

## Algorithm:

Create a new node (newNode) and allocate memory for it.

Set the data of the new node to the provided value.

If the list is empty, set the new node as the head.

If the list is not empty, traverse the list to find the last node.

Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.

## Program:

```
struct Node
{
    struct Node *prev;
    struct Node *next;
    float data;
}*head;

void insert(float data)
{
    struct Node* n=(struct Node*)malloc(sizeof(struct Node));
    struct Node* temp=head;
    n->data=data;
    n->next=NULL;
    if(head==NULL){
        head=n;
        return;
    }
    while(temp->next!=NULL){
        temp=temp->next;
    }
    temp->next=n;
    
    
}

```
## Output:


<img width="520" height="532" alt="image" src="https://github.com/user-attachments/assets/e2c24812-e025-40fb-970b-c3798dd713c3" />

## Result:

Thus, the program to insert an element in doubly linked list is verified successfully.

# EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST
## Aim:

To write a C function that deletes a given element from a linked list.

## Algorithm:


Check if the Linked List is Empty: o If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.

Traverse the Linked List: o Start from the head node and iterate through the list to find the node that contains the given element (data).

Handle Deletion of the First Node: o If the element to be deleted is found in the head node:  Update the head of the linked list to point to the next node (i.e., head = head->next).  Free the memory allocated to the node to be deleted.  Exit the function.

Traverse and Delete from the Middle or End: o If the element is not in the head node, continue traversing the list by checking each node’s next pointer. o When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next). o Free the memory allocated to the node to be deleted.

Handle the Case when the Element is Not Found: o If the element is not found in any node, print a message indicating the element is not present in the list.

End the Function.

## Program:
```
struct Node
{
    int data; 
    struct Node *next;
}*head;
void display()
{
    struct Node* temp=head;
    while(temp!=NULL)
    {
        printf("%d ",temp->data);
        temp=temp->next;
    }
}
void insert(int data)
{
    struct Node* temp=head;
    struct Node* ptr=(struct Node*)malloc(sizeof(struct Node));
    ptr->data=data;
    ptr->next=NULL;
    if(head==NULL)
    {
        head=ptr;
    }else
 {
        while(temp->next!=NULL)        {
            temp=temp->next;
        }
        temp->next=ptr;
    }
}
void search(int data)
{
    int i=1;
    struct Node* temp=head;
    if(head==NULL)
    {
        printf("Elements not found");
    }else
    {
        while(temp!=NULL)
        {
            
            if(temp->data==data)
            {
                printf("item %d found at location %d\n",data,i);
                return;
            }
            i++;
            temp=temp->next;
        }
        printf("Item not found\n");
    }
}
void delete()
{
    struct Node* temp=head;
    if(head==NULL)
    {
        printf("UNDERFLOW");
    }else
    {
        head=head->next;
        free(temp);
        printf("Node deleted\n");
    }
    
}

```

## Output:

<img width="790" height="635" alt="image" src="https://github.com/user-attachments/assets/89314d22-b061-485a-bc13-aca1c0fb52f8" />

## Result:

Thus, the function that deletes a given element from a linked list is verified successfully.
