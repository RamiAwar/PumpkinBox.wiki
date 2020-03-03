## Overview:

Classes Abstracted by OpsCore: 
- VertexBuffer
- VertexArray
- IndexBuffer
- Shader
- Renderer
- RenderCommand

## Setup Code
```
// ----------- Square inits ---------------------------
float square_vertices[3 * 4] = {
    -0.5f, -0.5f, 0.0f,
     0.5f, -0.5f, 0.0f,
    -0.5f,  0.5f, 0.0f,
     0.5f,  0.5f, 0.0f
};

uint32_t square_indices[6] = { 0, 1, 2, 2, 3, 1 };

oc::BufferLayout squareLayout = {
  {
    oc::ShaderDataType::Float3, "a_pos"
  }
};

std::shared_ptr < oc::VertexBuffer > square_vb;
std::shared_ptr < oc::VertexArray > square_va;
std::shared_ptr < oc::IndexBuffer > square_ib;

std::shared_ptr < oc::Shader > square_shader;

std::string square_vertex_shader_src = R "(
  #version 330 core

  layout(location = 0) in vec3 a_Position;

  out vec3 v_Position;

  void main() {
    v_Position = a_Position * 0.5 + 0.5;
    gl_Position = vec4(a_Position.x + 0.5, a_Position.y, a_Position.z, 1.0);
  }
)
";

std::string square_fragment_shader_src = R"( 
  #version 330 core

  layout(location = 0) out vec4 color;

  in vec3 v_Position;
  void main() {
    color = vec4(v_Position.x + 0.1, v_Position.y + 0.2, 0.5, 1.0);
  }

)
";

// Setting up square
square_vb.reset(oc::VertexBuffer::Create(square_vertices, sizeof(square_vertices)));
square_vb - > SetLayout(squareLayout);

square_va.reset(oc::VertexArray::Create());
square_va - > AddVertexBuffer(square_vb);

square_ib.reset(oc::IndexBuffer::Create(square_indices, sizeof(square_indices)));
square_va - > SetIndexBuffer(square_ib);

square_shader.reset(new oc::Shader(square_vertex_shader_src, square_fragment_shader_src));
```

## OnUpdate() Code
```
oc::RenderCommand::SetClearColor({ 0.1f, 0.1f, 0.1f, 1 });
oc::RenderCommand::Clear();

oc::Renderer::BeginScene();

square_shader->Bind();
oc::Renderer::Submit(square_va);
		
oc::Renderer::EndScene();
```