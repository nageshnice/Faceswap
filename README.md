ReActor Face-Swap + 4× Upscale — README
Workflow file: reactor-faceswap-scaleby-fixed2.json
Goal: Take a target image (the body/scene) and a source face image, swap the face with ReActor, then upscale the result 4× and save.

What the graph does
LoadImage (id 1) → target image (the person/scene you want to keep).
LoadImage (id 2) → source face (the face you want to place onto the target).
ImageScaleBy (id 12, 1× bilinear) → pre-scale/prepare the target (kept at 1× here; useful if you later need to normalize size).
ReActorFaceSwap (id 10) → swaps the face from source (id 2) onto target (id 12).
ImageScaleBy (id 9, 4× lanczos) → upscales the swapped result.
SaveImage (id 4) → writes the final image (FaceSwap_Upscaled_#####.png).
If you want even better quality, replace step 5 with an AI upscaler (Real-ESRGAN/4×-UltraSharp) and add a face-restoration pass (CodeFormer/GFPGAN) after it — see “Optional Enhancements”.

Requirements (download & install)
1) Custom nodes
ComfyUI-ReActor (provides the ReActorFaceSwap node).
Install via ComfyUI-Manager → Custom Nodes → search “ReActor”, or clone into ComfyUI/custom_nodes/.
2) Models (required)
Place each file in the exact folder shown (relative to your ComfyUI root, e.g. C:\ComfyUI\):

Face swapper (InsightFace):
inswapper_128.onnx
→ ComfyUI/models/insightface/inswapper_128.onnx
(If the insightface folder doesn’t exist, create it.)
Face detector (used by ReActor):
retinaface_resnet50 (buffalo_l pack). The easiest is to download the buffalo_l bundle and extract it.
→ ComfyUI/models/insightface/buffalo_l/ (folder containing det_10g.onnx, etc.)
The ReActor node will reference retinaface_resnet50 in its widget (already set).
Face restoration (optional but recommended):
codeformer-v0.1.0.pth
→ ComfyUI/models/facerestore_models/codeformer-v0.1.0.pth
If ComfyUI-Manager is installed, you can also let it fetch these models on first run; the paths above are where they should end up.

3) Optional upscalers (higher quality than lanczos)
Real-ESRGAN variants, e.g. RealESRGAN_x4plus.pth, RealESRGAN_x4plus_anime_6B.pth, or 4x-UltraSharp.pth.
→ ComfyUI/models/upscale_models/
Inputs you need to provide
Target image (LoadImage id 1): the photo/scene where you want the new face.
Example: pasted/image (15).png in your JSON.
Source face (LoadImage id 2): a clear, front-ish face that will be swapped in.
Example: pasted/image (7).png in your JSON.
Image tips
Use reasonably high-res, well-lit faces (front or slight angle).
Avoid heavy occlusions (sunglasses, masks) on the source face.
If results look off, try a different source crop or use the “face boost” input on ReActor (see below).
How to run
Open ComfyUI → Load → select reactor-faceswap-scaleby-fixed2.json.
In LoadImage (id 1), choose your target image.
In LoadImage (id 2), choose your source face image.
Queue Prompt (Run).
Output is saved under ComfyUI/output/ with prefix FaceSwap_Upscaled.
Node/widget settings (as in your JSON)
ReActorFaceSwap (id 10) widgets (in order):
enabled: true
swap model: inswapper_128.onnx
detector: retinaface_resnet50
restore model: codeformer-v0.1.0.pth (used internally for a light restore)
face index (target): 1
face index (source): 1
swap in source: no
swap in target: no
gender detect: 0 (off)
console log level: 0
face boost scale: 1
ImageScaleBy (id 9) → lanczos, 4.
ImageScaleBy (id 12) → bilinear, 1.
SaveImage (id 4) → filename_prefix: "FaceSwap_Upscaled".
File & folder map (quick reference)
Code
C:\ComfyUI\
  ├─ ComfyUI\
  ├─ custom_nodes\
  │    └─ ComfyUI-ReActor\          ← ReActor custom node
  ├─ models\
  │    ├─ insightface\
  │    │    ├─ inswapper_128.onnx
  │    │    └─ buffalo_l\            (det_10g.onnx, etc.)
  │    ├─ facerestore_models\
  │    │    └─ codeformer-v0.1.0.pth
  │    └─ upscale_models\            (optional Real-ESRGAN models)
  └─ output\                         (final images saved here)
Optional Enhancements (drop-in)
If you want a stronger “enhance” chain, insert between node 9 and node 4:

RealESRGAN Upscaler (4×) → use RealESRGAN_x4plus.pth (or 4x-UltraSharp.pth).
Replace the 4× lanczos (node 9) or chain after it.
Face Restore (CodeFormer/GFPGAN) → run after the upscaler with weight 0.5–0.7 (lower = more faithful, higher = more correction).
Sharpen (Unsharp Mask) → small strength 0.3–0.5, radius ∼1.0.
Wire as: ReActor → (RealESRGAN 4×) → FaceRestore → SaveImage.

Troubleshooting
No output / prompt error → make sure SaveImage (or a Preview node) is connected at the end.
“Model not found” → check the exact paths above; restart ComfyUI after adding models.
Identity drifts / waxy skin → lower CodeFormer weight (in ReActor and/or the dedicated restore node) to 0.3–0.5.
Wrong face swapped → change face index widgets in ReActor (try 0, 1, 2).
Blurry upscale → switch from lanczos to Real-ESRGAN (4x-UltraSharp is a good all-rounder).
If you want, I can give you a tiny JSON patch that inserts a Real-ESRGAN + CodeFormer pass between nodes 9 and 4 with the links pre-wired.
