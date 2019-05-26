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

2. The combined format method.


* Advantage:
    1. VBO combine the DisplayList(Fast,but need re-comile after vertex change) and VertexArray(support variable Vertex data,but too much function call).
    2. VBO is a server's buffer,you can delete vertex data in client's memory after allocating and initlizing by glBufferData method.Furthermore,You can use glMapBuffer clone it from server's buffer to client memory,make some changes.
* Disadvantage:
    1. Its efficiency is still little lower than DisplayList because you need to call the function glVertexPointer in every frame.Therefore,we have VAO. 

## Vertex Array Objet(VAO is Best)


## Reference :+1:
1. [OpenGl Vertex Specification](https://www.khronos.org/opengl/wiki/Vertex_Specification#Interleaved_arrays)
2. [OpenGl Vertex Specification Best Practices](https://www.khronos.org/opengl/wiki/Vertex_Specification_Best_Practices)
3. [songho OpenGL Display List Tutorial](http://www.songho.ca/opengl/gl_displaylist.html)
4. [songho OpenGL Vertex Array Tutorial](http://www.songho.ca/opengl/gl_vertexarray.html)
5. [songho OpenGl Vertex Buffer Object Tutorial](http://www.songho.ca/opengl/gl_vbo.html)