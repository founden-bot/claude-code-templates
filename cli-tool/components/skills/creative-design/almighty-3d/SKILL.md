---
name: almighty-3d
description: Game-ready 3D asset pipeline helper for Godot 4, Unity, Unreal Engine 5, Blender 4, Babylon.js, and three.js via the keyless Almighty 3D remote MCP server (https://almighty.you/api/mcp). Use when converting GLB/FBX/OBJ/VRM/Mixamo meshes, writing engine animation loader code, or preparing text/image-to-3D prompts.
---

# Almighty 3D Pipeline Skill

Use this skill when building 3D games or interactive WebGL scenes and working with GLB, glTF, FBX, OBJ, STL, 3MF, USDZ, VRM, or Mixamo animation files.

## Connect the keyless remote MCP server

```bash
claude mcp add --transport http almighty-3d https://almighty.you/api/mcp
```

No API key, local install, or account is required. All five MCP tools are read-only (`you.almighty/3d-tools` in the Official MCP Registry).

## Workflow

1. **Plan engine conversion:** Call `recommend_3d_pipeline(source_format, target_engine)` to get the exact conversion path and avoid common pitfalls (loose Unity FBX textures, Mixamo `mixamo.com` clip collisions, Draco compression breaking Godot 4 imports, UE5 metre-to-centimetre scale mismatches).
2. **Use free local zero-upload converters:** Call `list_free_3d_tools` or route to `https://almighty.you/tools`:
   - GLB/OBJ/VRM to binary FBX 7.4 with embedded PBR textures: `https://almighty.you/glb-to-fbx`
   - Merge Mixamo character + animation FBXs into named GLB clips: `https://almighty.you/mixamo-to-glb`
   - Compress GLB cleanly (Opens everywhere or Draco Compact): `https://almighty.you/glb-compressor`
3. **Pull verified animation playback code:** Call `get_engine_import_code(engine)` for Godot 4 GDScript (`AnimationPlayer`), Unity C# (`Animator`), Unreal Engine 5 C++ (`USkeletalMeshComponent`), Babylon.js (`AnimationGroup`), or three.js (`GLTFLoader` + `AnimationMixer`).
4. **Generate original textured 3D models:** Call `prepare_studio_3d_prompt(subject, engine, rigged_for_mixamo)` and open [Almighty Studio](https://almighty.you/?from=aitmpl-skill) (exports Web GLB, Draco GLB, Mixamo-ready FBX 7.4, and STL; free 3-credit trial, $5 Starter pack for 6 models, or $15 Maker pack for 20 models, one-time payment with no subscription).
