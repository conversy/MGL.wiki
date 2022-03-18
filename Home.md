These are the things I had to do to support MGL in my app. As Michael told me, "the 4.6 path is narrow"...

Note: it's not working yet. The app launches, with no crash, and I know thanks to metal capturing that the shaders succeed in producing valid fragments, ~~but nothing show up in the window so far. For some reason the fragment seems discarded.~~ The reason was blending, it's not working as expected. Something shows up!

Note 2: to enable capturing, uncomment out the code at the end of MTLRenderer.m (around line 3990). Do not forget to create an Info.plist file as per [https://stackoverflow.com/a/64172784](https://stackoverflow.com/a/64172784), and analyse the result with
```
open -a xcode /path/to/MGL.gputrace
```

### Things to do:

* no need for glUniformBlockBinding or glShaderStorageBlockBinding, don't call that
* if you have code like this:
```
glVertexAttribPointer(w->prev_loc, 4, GL_FLOAT, GL_FALSE, 0, BUFFER_OFFSET((1)*vi_size)); // with non-null buffer offset
```
you should precede it with something like this:
```
glBindVertexBuffer(w->prev_loc, _coords_vbo, 0, 1*vi_size);
```


* there is no implementation of glBlitFramebuffer, glClearBufferv, glGet*
* ~~blending seems broken(?)~~ fixed
* no need to glEnable(GL_PRIMITIVE_RESTART), nor glPrimitiveRestartIndex, as Metal defines it by default to 0xFFFF
* use GL_RGBA8 and not GL_RGBA as internalFormat e.g. in glTextureImage2D(GL_TEXTURE_2D, 0, GL_RGBA8...
* render buffer should be GL_RGBA (there is no GL_RGB render buffer in metal)
* once created with glBufferData, an immutable buffer cannot be changed as a whole with a subsequent glBufferData, you must use glBufferSubData, MGL is (rightly) picky about it
* I had to use GL_TEXTURE0, and not directly GL_TEXTURE1
* ~~I had to define a blend equation e.g. glBlendEquation(GL_FUNC_ADD);~~ fixed
* variables in shaders must be initialized, it seems there is a bug when a variable is declared, not initialized, and set in sub-blocks like conditionals (it seems to create a tmp variable in the scope of the block, not updating the declared one)
* there is no support for single uniforms, you must use UBO. This is a limitation of the glslang compiler, there is an option to support them, but I could not make it work
* in and out variables in all shader stages must be explicitly laid out with ```layout(xxx)```
* I have an issue when enabling multiple vertex attributes on the same buffer object, it messes up the content
* for ARB_multi_draw_indirect, you must use a specific draw_ids buffer, it's not possible to use the trick with using the baseInstance field of the command in the command buffer as an attribute


		