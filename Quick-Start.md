# Making your first Windows Using raylib as renderer

1. Download or clone clay.h and include it after defining `CLAY_IMPLEMENTATION` in one file.

```C
// Must be defined in one file, _before_ #include "clay.h"
// Just copy the clay.h and the clay_renderer_raylib.c files in the folder you'r working
#define CLAY_IMPLEMENTATION
#include "clay.h"
#include "clay_renderer_raylib.c"

const uint32_t FONT_ID_BODY_24 = 0;

int main(void) {

	Clay_Raylib_Initialize(1280,720,"Hello World",FLAG_WINDOW_RESIZABLE);

        // Ask clay for how much static memory it needs using [Clay_MinMemorySize()](#clay_minmemorysize), create an Arena for it to use with
        //Clay_CreateArenaWithCapacityAndMemory(size, void *memory), and initialize it with
        //Clay_Initialize(arena, dimensions)

        // Disclamer: I'm using 32bit memory allocation because this app don't need more than that feel free to use 64bit for your projects 
	uint32_t clayRequiredMemory = Clay_MinMemorySize();

	Clay_Arena clay_memory = (Clay_Arena) {
		.capacity = clayRequiredMemory,
		.memory = malloc(clayRequiredMemory)
	};

	Clay_Initialize(clay_memory, (Clay_Dimensions) {
		.width  = GetScreenWidth(),
		.height = GetScreenHeight()
	});

    
        // Provide a `MeasureText(text, config)` function pointer with Clay_SetMeasureTextFunction(function) so that clay can measure and wrap text.
        // The function you use depends in the renderer
	Clay_SetMeasureTextFunction(Raylib_MeasureText);

       
        // Setting Font Measure using the renderer Raylib

         // As raylib needs a font path for render text
        // If your in linux can use the command `fc-list` for list all your fonts with their full paths
	Raylib_fonts[FONT_ID_BODY_24] = (Raylib_Font) {
            .font = LoadFontEx("your font path",24,0,0),
            .fontId = FONT_ID_BODY_24,
       };

       SetTextureFilter(Raylib_fonts[FONT_ID_BODY_24].font.texture, TEXTURE_FILTER_TRILINEAR);


	while (!WindowShouldClose()) {
                // Call Clay_SetLayoutDimensions(dimensions) if the window size of your application has changed
		Clay_SetLayoutDimensions((Clay_Dimensions) {
			.width  = GetScreenWidth(),
			.height = GetScreenHeight()
		});

                // Call Clay_BeginLayout() and declare your layout using the provided macros.
		Clay_BeginLayout();

		CLAY(
			CLAY_RECTANGLE({ .color = {45,43,43,255} }),
                        // Layout config is just a struct that can be declared statically, or inline
                        /*
                         *
                         * 	Clay_LayoutConfig centred_layout = ( Clay_LayoutConfig ) { 
		         * .sizing = { .height = CLAY_SIZING_GROW(), .width = CLAY_SIZING_GROW() },
                         * .layoutDirection = CLAY_TOP_TO_BOTTOM, .childAlignment = { .x = CLAY_ALIGN_X_CENTER, .y = CLAY_ALIGN_Y_CENTER, } };
                         * CLAY_LAYOUT( centred_layout )
                         */
			 CLAY_LAYOUT({ 
				.sizing = {
					.height = CLAY_SIZING_GROW(), 
					.width = CLAY_SIZING_GROW() 
				},
				.layoutDirection = CLAY_TOP_TO_BOTTOM,
				.childAlignment = {
					.x = CLAY_ALIGN_X_CENTER,
					.y = CLAY_ALIGN_Y_CENTER,
				},
			}),
                                
                	CLAY_TEXT(
				CLAY_STRING("Hello World"), 
				CLAY_TEXT_CONFIG({ 
					.fontSize = 24, 
					.textColor = {225, 255, 255, 255} ,
					})
				)
		) { }; 


		Clay_RenderCommandArray renderCommandsArray = Clay_EndLayout();



		BeginDrawing();
		ClearBackground(BLACK);
		Clay_Raylib_Render(renderCommandsArray);
		EndDrawing();

	}
	return 0;
}
```
Compile code(You must install raylib library)
```bash
cc -lraylib -lm -o main main.c
```
## Result of the [code](example/hello-world-raylib-renderer)
![image](https://github.com/user-attachments/assets/604ce3e7-9844-4869-bc65-9f9b083d3786)

