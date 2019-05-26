# OpenGL Vertex Specification
Vertex Specification is the process of setting up the necessary objects for rendering with a particular shader program, as well as the process of using those objects to render.

## Immediate Mode(Old OpenGL spcfification,Don't use it anymore)
It's OpenGL oldest vertex specification,and is deprecated now.

1. Draw Process
    ```C++
        glBegin(GL_TRIANGLES);  // draw a cube with 12 triangles
            glColor3f(1, 0, 0); // set vertex color to red
            glVertex3fv(v0);    // v0-v1-v2
            glVertex3fv(v1);
            glVertex3fv(v2);
        glEnd();
    ```
Too much function call and redundant usage of vertex data.

## DisplayList
Display list is a group of OpenGL commands that have been stored (compiled) for later execution.

1. Prepare Process
    ```C++ 
       GLuint &obj = glGenLists();
       glNewList(obj,ListMode); //ListMode = GL_COMPILE or GL_COMPILE_AND_EXCEUTE
       //use commmand like ,OpenSceneGraph use it in OSG::AttributeDispatchers::assignVertexAttribDispatchers
       //  glVertexAttrib1fv(GLuint index,GLfloat *v);
       //  glVertexAttrib2fv(GLuint index,GLfloat *v);             
       //  glVertexAttrib3fv(GLuint index,GLfloat *v); 
       //  glVertexAttrib4fv(GLuint index,GLfloat *v); 
       glEndList();
    ```
2. Draw Process
    ```C++
       glCallList(obj);
    ```

* Advantage
    1. Once a display list is created, all vertex and pixel data are evaluated and copied into the display list memory on the server machine. **It is only one time process.**

    2. After the display list has been prepared (compiled), you can reuse it repeatedly without re-evaluating and re-transmitting data over and over again to draw each frame. **Display list is one of the fastest methods to draw static data**,because vertex data and OpenGL commands are cached in the display list and minimize data transmissions from the client to the server side. It means that it reduces CPU cycles to perform the actual data transfer.

    3. display list can be shared with many clients, since it is server state.
    
    4. For optimal performance, put matrix transforms, lighting and material calculation inside display list if possible, so OpenGL processes these expensive computations only once while display list is created, and stores the last results into the display list.

* Disadvantage
    1. Once a display list is compiled, it cannot be modified later.If you modfify the data,display list need to be compiled too.

## VertexArray（deprecated like immediate mode）
It spport variable vertex data,but you must pack vertex data in draw process of every frame.

It's much more slower than display list,but reduces the number of function calls and redundant usage of shared vertices compared to immediate mode(glBegin and glEnd). 

1. Draw Process
    ```C++
        GLfloat vertices[] = {...};// 3 of vertex coords
        glEnableClientState(GL_VERTEX_ARRAY);
        //glEnableClientState(GL_NORMAL_ARRAY);
        //glEnableClientState(GL_COLOR_ARRAY);
        //glEnableClientState(GL_TEXTURE_COORD_ARRAY);
        glVertexPointer(3, GL_FLOAT, 0, vertices);//specify pointer to vertex coords array
        //glNormalPointer():  specify pointer to normal array
        //glColorPointer():  specify pointer to RGB color array
        //glIndexPointer():  specify pointer to indexed color array
        //glTexCoordPointer():  specify pointer to texture cords array
        //glEdgeFlagPointer():  specify pointer to edge flag array
    ```
* Advantage: lower the function call than Immediate mode.
* Disadvantage:Need to Transmit vertex data in every frame.

## Vertex Buffer Object(VBO,use VAO instead)
A Vertex Buffer Object (VBO) is the common term for a normal Buffer Object when it is used as a source for vertex array data.

Two ways to use buffer objects as the source for vertex data:
1. The combined format method.
    1. Prepare Process
    ```C++
        GLfloat vertices[] = {
            0.0f, 0.0f,
            1.0f, 0.0f, 
            0.0f, 1.0f
        }

        GLuint vbo;
        //Generate unused Cache Buffer name
        glGenBuffer(1, &vbo);
        //Bind Array Buffer
        glBindBuffer(GL_ARRAY_BUFFER, vbo);
        //creates and initializes a buffer object's data store
        glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STREAM_DRAW); 
    ```

    2. Draw Process
        ```C++
            glBindBuffer(GL_ARRAY_BUFFER, vboId);
            glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, iboId);
            //use VertexAttribute After OpenGL3
            //like glEnableVertexAttributeArray(GLuint index);
            glEnableClientState(GL_VERTEX_ARRAY); //enable vertex array 
            //glEnableClientState(GL_NORMAL_ARRAY);
            //glEnableClientState(GL_COLOR_ARRAY);
            //glEnableClientState(GL_TEXTURE_COORD_ARRAY);
            //Use glVertexAttributePointer after OpenGL3
            //glVertexAttributePointer(GLuint index,GLint size,GLenum type,GLboolean    normalized,GLsizei stride,const GLvoid * pointer);
            glVertexPointer(3, GL_FLOAT, 0, 0); 
            //glNormalPointer
            //glColorPointer
            //glTexCoordPointer
            glDisableClientState(GL_VERTEX_ARRAY);  // disable vertex arrays
            glBindBuffer(GL_ARRAY_BUFFER, 0);
            glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, 0);
        ```
    
        **Caution:Nothing! Changing the GL_ARRAY_BUFFER binding changes nothing about vertex attribute 0. Only calls to glVertexAttribPointer can do that.**

* Advantage:
    1. VBO combine the DisplayList(Fast,but need re-comile after vertex change) and VertexArray(support variable Vertex data,but too much function call).
    2. VBO is a server's buffer,you can delete vertex data in client's memory after allocating and initlizing by glBufferData method.Furthermore,You can use glMapBuffer clone it from server's buffer to client memory,make some changes.
* Disadvantage:
    1. Its efficiency is still little lower than DisplayList because you need to call the function `glVertexPointer` in every frame.Therefore,we have VAO. 

## Vertex Array Objet(VAO is Best)
 A Vertex Array Object (VAO) is an OpenGL Object that stores all of the state needed to supply vertex data (with one minor exception noted below).

 It stores the format of the vertex data as well as the Buffer Objects providing the vertex data arrays. **Note that VAOs do not copy, freeze or store the contents of the referenced buffers** - if you change any of the data in the buffers referenced by an existing VAO, those changes will be seen by users of the VAO.

As OpenGL Objects, VAOs have **the usual creation, destruction, and binding functions: glGenVertexArrays, glDeleteVertexArrays, and glBindVertexArray.** The latter is different, in that there is no "target" parameter; there is only one target for VAOs, and glBindVertexArray binds to that target.

Vertex attributes are numbered from 0 to **GL_MAX_VERTEX_ATTRIBS** - 1. Each attribute can be enabled or disabled for array access. **When an attribute's array access is disabled, any reads of that attribute by the vertex shader will produce a constant value** instead of a value pulled from an array.

A newly-created **VAO has array access disabled for all attributes.** Array access is enabled by binding the VAO in question and calling:
        
```c++
void glEnableVertexAttribArray(GLuint index​);
```

Caution:
1. The compatibility OpenGL profile makes VAO object 0 a default object. The core OpenGL profile makes VAO object 0 not an object at all. So if VAO 0 is bound in the core profile, you should not call any function that modifies VAO state. This includes binding the `GL_ELEMENT_ARRAY_BUFFER` with `glBindBuffer`.


VAO Abstract Data Structure
```C++
    struct VertexAttribute  
    {  
        bool bIsEnabled = GL_FALSE;  
        int iSize = 4; //This is the number of elements in this attribute, 1-4.  
        unsigned int iStride = 0;  
        VertexAttribType eType = GL_FLOAT;  
        bool bIsNormalized = GL_FALSE;  
        bool bIsIntegral = GL_FALSE;  
        void * pBufferObjectOffset = 0;  
        BufferObject * pBufferObj = 0;  
    };  
    
    struct VertexArrayObject  
    {  
        BufferObject *pElementArrayBufferObject = NULL;  
        VertexAttribute attributes[GL_MAX_VERTEX_ATTRIB];  
    }  
```
So Don't unbind `GL_ELEMENT_ARRAY_BUFFER` before unbind VAO.

1. Prepare Process
```C++
// 1. bind Vertex Array Object
glBindVertexArray(VAO);
// 2. copy our vertices array in a vertex buffer for OpenGL to use
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
// 3. copy our index array in a element buffer for OpenGL to use
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, EBO);
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices, GL_STATIC_DRAW);
// 4. then set the vertex attributes pointers
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);  
```

2. Draw Process
```C++
glUseProgram(shaderProgram);
glBindVertexArray(VAO);
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0)
glBindVertexArray(0);
```

Summary:VAO and VBO are the ways to optimize the effiency of transfering Vertex Data.VBO balance the the effiency of transfering vertex data and the supporting of variable vertex data.Furthermore VAO **stores the state of drawing **to simplify the draw process and decrease the function calls.


## Reference :+1:
1. [OpenGl Vertex Specification](https://www.khronos.org/opengl/wiki/Vertex_Specification#Interleaved_arrays)
2. [OpenGl Vertex Specification Best Practices](https://www.khronos.org/opengl/wiki/Vertex_Specification_Best_Practices)
3. [songho OpenGL Display List Tutorial](http://www.songho.ca/opengl/gl_displaylist.html)
4. [songho OpenGL Vertex Array Tutorial](http://www.songho.ca/opengl/gl_vertexarray.html)
5. [songho OpenGl Vertex Buffer Object Tutorial](http://www.songho.ca/opengl/gl_vbo.html)