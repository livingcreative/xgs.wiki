Here are presented code snippets for different xgs API features.   
1. [[Triangle|examples#1-triangle]]

## 1. Triangle

This example shows how to initialize xgs renderering system and render a simple triangle. To be able to use xgs system
you need to obtain xgs system object:
```c++
IxGS gs = nullptr;
xGSCreate(&gs);
```

Having correct pointer to xgs object, you need to create renderer:
```c++
// set-up renderer description struct
GSrendererdescription renderdesc = GSrendererdescription::construct();
renderdesc.widget = GSwidget(WindowHandle);
// here you can set specific properties for default RT
// but it should work fine with default ones

// create renderer
gs->CreateRenderer(renderdesc);
```
Renderer is a part of xgs system and there's no separate object for it. It can be treaded as a
internal state - renderer exists after successful call to `CreateRenderer` up until call to `DestroyRenderer`. 
After renderer setup all xgs stuff is available, you can create other xgs objects and issue rendering
commands.

To render even simple geometry you need a place to store geometry data. That's geometry buffer
object is needed for. Here's example of simple geometry buffer allocation:
```c++
// declare vertex data layout
GSvertexcomponent vertex_decl[] = {
    GSVD_POS, 0, GS_DEFAULT, "pos", // vertex position
    GSVD_END                        // end of declaration
};

// set-up geometry buffer description struct
GSgeometrybufferdescription gbdesc = {
    GS_GBTYPE_STATIC, // buffer type - static
    3, 0,             // 3 vertices and 0 indices
    vertex_decl,      // vertex data layout declaration
    GS_INDEX_NONE,    // no indices
    0                 // no flags
};

// create geometry buffer object
IxGSGeometryBuffer buffer = nullptr;
gs->CreateObject(GS_OBJECTTYPE_GEOMETRYBUFFER, &gbdesc, reinterpret_cast<void**>(&buffer));

// vertex data
float vertices[] = {
    -1, -1, 0,
     0,  1, 0,
     1, -1, 0
};

// lock buffer and fill in vertex data
GSptr p = buffer->Lock(GS_LOCK_VERTEXDATA, 0, nullptr));
memcpy(p, vertices, sizeof(vertices));
buffer->Unlock();
```

After that you need geometry object, which holds information about primitive type and
location inside buffer. For static buffers geometry allocated contiguously in order of
geometry object construction.
```c++
// set-up geometry description struct
GSgeometrydescription gdesc = GSgeometrydescription::construct();
gdesc.type = GS_PRIM_TRIANGLES;    // render triangles
gdesc.indexformat = GS_INDEX_NONE; // no indexing
gdesc.vertexcount = 3;             // 3 vertices
gdesc.indexcount = 0;              // no indices
gdesc.buffer = buffer;             // buffer in which geometry will be allocated

// create geometry object
IxGSGeometry geometry = nullptr;
gs->CreateObject(GS_OBJECTTYPE_GEOMETRY, &gdesc, reinterpret_cast<void**>(&geometry));
```

The final and most important object for proper xgs work is state object. State object
defines most of the 3D pipeline configuration.
> Currently shader source should be in GLSL because there's only OpenGL implementation available.   
> Eventually unified shader language will be developed specially for xgs   

```c++
// state object needs input configuration, geometry buffer object
// can be statically bound to state and this feature is used here for simplicity
GSinputlayout input[] = {
    GSI_STATIC, vertex_decl, 0, buffer,
    GSI_END
};

// specify shader source, vertex and pixel shaders is a minimum requirement for
// rendering to work
const char *vs[] = {
    "#version 400 core\n"
    "in vec3 pos;\n"
    "void main() {\n"
    "    gl_Position = vec4(pos, 1);\n"
    "}\n",
    nullptr
};

const char *ps[] = {
    "#version 400 core\n"
    "out vec4 result;"
    "void main() {\n"
    "    result = vec4(0, 1, 0, 1);\n"
    "}\n",
    nullptr
};

// set-up shader parameters layout
GSparameterlayout parameters[] = {
    GSP_END // end of declaration, no parameters
};

// set-up state object description struct
GSstatedescription statedesc = GSstatedescription::construct();
statedesc.inputlayout = input;
statedesc.vs = vs;
statedesc.ps = ps;
statedesc.parameterlayout = parameters;
statedesc.colorformats[0] = GS_COLOR_DEFAULT;
statedesc.depthstencilformat = GS_DEPTH_DEFAULT;

// create state object
IxGSState state = nullptr;
gs->CreateObject(GS_OBJECTTYPE_STATE, &statedesc, reinterpret_cast<void**>(&state));
```

Finally everything is set-up and xgs system now ready for rendering, here's example for
simple rendering loop:
```c++
// get current RT size
GSsize sz;
gs->GetRenderTargetSize(sz);

// clear RT
gs->Clear(true, true, false, GScolor::construct(0.4f, 0.7f, 1.0f), 1.0f, 0);

// define viewport to cover full RT area
GSrect vp = { 0, 0, sz.width, sz.height };
gs->SetViewport(vp);

// set state
gs->SetState(state);

// render triangle geometry
gs->DrawGeometry(geometry);

// display result
gs->Display();
```

To proper shutdown xgs you need to clean-up all objects, destroy renderer and release xgs
system object:
```c++
state->Release();
geometry->Release();
buffer->Release();

gs->DestroyRenderer(true);
gs->Release();
```
