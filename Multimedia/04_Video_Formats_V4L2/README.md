# 04 · Video formats in memory: counting the bits, stride, tiling, HDR and V4L2

[Topic 01](../01_Camera_ISP/README.md) ended with a frame stored as NV12. This topic goes one level deeper into that frame: how to work out the bits per pixel for any format by simple counting, what changes at 10-bit, how rows are laid out with stride and tiling, what HDR adds, which display link can carry which format, and how Linux moves these frames around with V4L2.

---

## Theory

### 1. Counting samples: where 24, 16, 12 and 8 bits per pixel come from

Every format name like 4:2:0 is just a rule for how many colour samples a small patch of pixels gets. To get the bits per pixel, draw the patch and count.

Take a patch **4 pixels wide and 2 rows tall** (8 pixels):

1. Put a **Y** (brightness) in every box. Every pixel always has its own Y.
2. The **middle number** is how many colour pairs the top row gets.
3. The **last number** is how many **new** colour pairs the bottom row gets. Zero means the bottom row reuses the top row's colour.
4. Each colour pair is **one Cb plus one Cr**: two samples.

![Counting Y and colour samples on a 4 x 2 patch](assets/01_chroma_counting.svg)

The colour pairs are written C1, C2 and so on. Boxes with the same C number inside one thick border share that colour pair.

| Format | Y | Colour pairs | Samples | Bits per pixel (8-bit) | Bytes per pixel |
|---|---|---|---|---|---|
| 4:4:4 | 8 | 8 | 8 + 8 + 8 = 24 | 24 × 8 ÷ 8 = **24** | 3 |
| 4:2:2 | 8 | 4 | 8 + 4 + 4 = 16 | 16 × 8 ÷ 8 = **16** | 2 |
| 4:2:0 | 8 | 2 | 8 + 2 + 2 = 12 | 12 × 8 ÷ 8 = **12** | 1.5 |
| 4:0:0 | 8 | 0 | 8 | 8 × 8 ÷ 8 = **8** | 1 |

**The formula:** `bits per pixel = samples in the patch × bits per sample ÷ pixels in the patch`

The two 8s in that table mean different things. The **× 8** is the bits in each sample (the bit depth). The **÷ 8** is the number of pixels in the 4 × 2 patch. A bigger patch gives the same answer as long as it has an even number of rows (colour in 4:2:0 is shared across pairs of rows): a 4 × 4 patch has 16 Y + 4 Cb + 4 Cr = 24 samples, and 24 × 8 ÷ 16 is still 12. The 4 × 2 patch is simply the smallest one where the J:a:b numbers work.

**4:0:0** has no colour at all, only brightness. It is a grayscale picture, used by monochrome and IR cameras.

Cb and Cr do not mean "blue" and "red". They are the blue-difference and red-difference values; the real colour of a pixel comes from Y, Cb and Cr together.

---

### 2. Why share colour at all

The eye sees far less detail in colour than in brightness, so sending less colour saves a lot of bits while the picture looks almost the same. The saving matters in three places:

| Where | Example |
|---|---|
| **Display link** | 4K60 10-bit HDR in 4:4:4 does not fit in HDMI 2.0's 18 Gbps, but 4:2:2 or 4:2:0 does |
| **DDR bandwidth** | The ISP, encoder and display each read and write half the data with 4:2:0 compared to 4:4:4 |
| **Storage and streaming** | H.264 and H.265 normally work in 4:2:0 to keep files small |

The price is colour bleeding on sharp edges such as desktop text. That is why PC monitors stay on 4:4:4 (or RGB).

**The standard and the hardware are two different things.** Both H.264 (High 4:4:4 Predictive profile) and H.265 (Range Extensions) allow 4:4:4. Many hardware encoder blocks still support only 4:2:0 and 4:2:2 (at 8 or 10 bits) plus 4:0:0, so the product guide of the actual block decides what you can feed it. The memory formats for those are NV12 (4:2:0) and NV16 (4:2:2) at 8 bits; a full 4:4:4 planar format is called YUV444P or I444, with three full-size planes.

---

### 3. 10-bit: the same counting, but the bytes don't fit neatly

At 10 bits the number of samples does not change, only the bits in each sample:

| Format | 8-bit | 10-bit |
|---|---|---|
| 4:4:4 | 24 | 24 × 10 ÷ 8 = **30** |
| 4:2:2 | 16 | 16 × 10 ÷ 8 = **20** |
| 4:2:0 | 12 | 12 × 10 ÷ 8 = **15** |
| 4:0:0 | 8 | 8 × 10 ÷ 8 = **10** |

Ten bits do not fit into bytes cleanly, so memory stores them in one of two ways:

![How 8-bit and 10-bit samples are stored](assets/02_bit_depth_storage.svg)

| Storage | How | 4:2:0 bytes per pixel | 1080p frame |
|---|---|---|---|
| 8-bit (NV12) | One sample per byte | 1.5 | ≈ 3.1 MB |
| 10-bit **packed** | Three samples in one 32-bit word, 2 bits wasted | ≈ 2 | ≈ 4.1 MB |
| 10-bit **padded** (P010) | Each sample in a 16-bit word, 6 bits wasted | 3 | ≈ 6.2 MB |

Packed saves memory and bandwidth. Padded is easier for software, because every sample starts on a 16-bit boundary.

---

### 4. Frame size: only the visible pixels go to memory

**Frame size in DDR = H active × V active × bytes per pixel**

For 1080p NV12: 1920 × 1080 × 1.5 = 3,110,400 bytes ≈ 3.1 MB. The 1.5 is simply the 12 bits per pixel divided by 8.

The **blanking** (front porch, sync, back porch) never goes into the frame buffer. H total and V total, which include blanking, are used only for **timing**: the pixel clock and the link rate. Blanking exists on the cable, not in DDR. (See [HDMI: blanking and the pixel clock](../03_HDMI/README.md#3-blanking-and-the-pixel-clock).)

| Use | Formula | 1080p60 |
|---|---|---|
| Memory per frame | H active × V active × bytes per pixel | 1920 × 1080 × 1.5 ≈ 3.1 MB (NV12) |
| Pixel clock | H total × V total × fps | 2200 × 1125 × 60 = 148.5 MHz |

---

### 5. Stride: how long one row really is in memory

**Stride** (also called pitch or line pitch) is the number of bytes from the start of one row to the start of the next. It is not fixed per format. It depends on three things: the bytes per pixel, the width, and the **alignment** the hardware needs (often 64 or 256 bytes). The extra bytes at the end of each row are padding.

![Stride: bytes from the start of one row to the start of the next](assets/03_stride.svg)

For a 1920-wide frame (with no extra padding needed):

| Format | Stride |
|---|---|
| RGB888 | 1920 × 3 = 5760 bytes |
| YUYV (4:2:2 packed) | 1920 × 2 = 3840 bytes |
| NV12 Y plane | 1920 bytes |
| NV12 UV plane | 1920 bytes: half the width (960 colour pairs) × 2 bytes (U + V) |

Planar and semi-planar formats have **one stride per plane**.

**What a wrong stride looks like:** if the reader uses a different stride from the writer, each row starts a little off from the one before, so the picture looks **slanted or sheared**, often with diagonal stripes. A slanted image almost always means a stride or alignment mismatch between two blocks.

---

### 6. Two separate questions about a frame in memory

A pixel format answers two independent questions.

**Question 1: where do Y and the colour samples go?** This is packed, planar or semi-planar, covered in [topic 01, section 8](../01_Camera_ISP/README.md#8-how-the-bytes-sit-in-memory):

| Layout | Planes | Example | Typical user |
|---|---|---|---|
| Packed | 1, everything mixed | YUYV | USB webcams |
| Planar | 3: Y, U, V | I420 | Software codecs |
| **Semi-planar** | 2: Y, then U and V interleaved | **NV12, NV16** | Hardware: ISP, encoder, GPU, display |

**Question 2: in what order are the pixels stored?** This is linear or tiled:

![Linear vs tiled pixel order in memory](assets/04_linear_vs_tiled.svg)

| Order | How | Good for |
|---|---|---|
| **Linear** (raster) | Row after row | Displays and HDMI, which scan line by line |
| **Tiled** | One small 2D block (tile) after another | Encoders and GPUs, which work on blocks |

**Why tiled exists.** An encoder reads a 2D block at a time: a 16 × 16 macroblock in H.264, up to a 64 × 64 CTU in H.265. In linear order each row of that block sits in a different place in DDR, so the read keeps jumping. In tiled order the whole block is one continuous DDR burst: fewer DDR page misses and better bandwidth.

The two answers combine. "NV12 tiled" means semi-planar (question 1) stored in tiled order (question 2). Before a linear display can show it, the frame must be **detiled**, by a converter or a hardware block. There is no "semi-tiled": the "semi" belongs to semi-planar.

---

### 7. SDR and HDR

![SDR vs HDR brightness range](assets/05_sdr_vs_hdr.svg)

| | SDR | HDR |
|---|---|---|
| Peak brightness | About 100 nits | 1000 nits and more |
| Bit depth | 8-bit | 10 or 12-bit |
| Colour gamut | BT.709 | BT.2020 (wide) |
| Transfer curve | Gamma (BT.1886) | PQ (SMPTE ST 2084) or HLG |
| Metadata | None | Sent over HDMI in the blanking (Dynamic Range and Mastering InfoFrame) |

HDR needs more bits per sample because a much wider brightness range cut into only 256 steps would show visible banding. That is why HDR formats are 10-bit (for example P010).

| HDR format | Metadata | Notes |
|---|---|---|
| **HDR10** | Static (one setting for the whole video) | 10-bit; the base format every HDR TV supports |
| **HDR10+** | Dynamic (changes scene by scene) | 10-bit |
| **Dolby Vision** | Dynamic | Up to 12-bit |
| **HLG** | None | For broadcast; also plays correctly on SDR TVs |

---

### 8. Which display link carries what

| Display | HDMI | Typical maximum | Link |
|---|---|---|---|
| HD / Full HD, SDR | 1.4 | 1080p60 4:4:4, 4K30 | TMDS, 10.2 Gbps |
| 4K HDR TV | 2.0 | 4K60 8-bit 4:4:4; 4K60 10-bit HDR needs 4:2:2 or 4:2:0 | TMDS, 18 Gbps |
| 4K 120 Hz / 8K TV | 2.1 | 4K120 10-bit 4:4:4, 8K60 4:2:0 | FRL, up to 48 Gbps |

The rule of thumb: when the bandwidth runs short, a source **drops chroma first** (4:4:4 → 4:2:2 → 4:2:0) rather than resolution. The source learns what the TV accepts from the **EDID**.

| Abbreviation | Full form |
|---|---|
| TMDS | Transition Minimized Differential Signaling: 3 data lanes + 1 clock lane, 8b/10b (HDMI 1.x and 2.0) |
| FRL | Fixed Rate Link: 4 data lanes, clock recovered from the data, 16b/18b (HDMI 2.1) |
| EDID | Extended Display Identification Data: the TV's table of supported modes, formats, HDR and audio, read over DDC (I2C) |

---

### 9. V4L2: how Linux moves video frames

**V4L2 (Video4Linux2)** is the Linux kernel's framework and API for video devices: cameras, ISPs, codecs and capture cards. It gives every video device the same interface, `/dev/videoX`, so an application works with any camera without knowing its registers.

![Where V4L2 sits](assets/06_v4l2_stack.svg)

**Whose driver is it?** V4L2 itself is not one driver. It is the framework that drivers plug into:

| Part | Written by |
|---|---|
| V4L2 core, videobuf2, media controller | The Linux kernel community, the same for every board |
| Sensor driver (for example IMX219, OV5640) | The sensor vendor or the community |
| CSI-2 receiver, ISP and DMA drivers | The SoC vendor |

#### How V4L2 allocates memory

The **videobuf2 (vb2)** layer manages the buffers. The application picks one of three memory types:

| Type | Who allocates | When to use |
|---|---|---|
| **MMAP** | The kernel driver | The default and simplest |
| **USERPTR** | The application (malloc) | Rarely; the memory must suit the DMA |
| **DMABUF** | Another device (GPU, display, encoder) | **Zero-copy** sharing between devices |

The driver picks a vb2 allocator that matches its DMA hardware:

- `vb2-dma-contig`: one physically contiguous buffer, from **CMA**. Most SoC DMA engines need this (unless an IOMMU stitches pages together).
- `vb2-dma-sg`: scattered pages, for DMA engines with scatter-gather.
- `vb2-vmalloc`: USB cameras, where the CPU copies the data.

![The V4L2 buffer loop](assets/07_v4l2_buffer_loop.svg)

The capture sequence with MMAP buffers:

1. `VIDIOC_S_FMT`: set 1920 × 1080 NV12. The driver works out the buffer size and stride.
2. `VIDIOC_REQBUFS`: ask for, say, 4 buffers. The kernel allocates them.
3. `VIDIOC_QUERYBUF` and `mmap()`: the application gets a pointer to each buffer.
4. `VIDIOC_QBUF` × 4: hand the empty buffers to the driver.
5. `VIDIOC_STREAMON`: start the DMA.
6. Loop: the DMA fills a buffer, the application takes it with `VIDIOC_DQBUF`, processes it, and gives it back with `VIDIOC_QBUF`.
7. `VIDIOC_STREAMOFF` to stop.

How the buffer's DDR address reaches the hardware is in [topic 02, section 5](../02_ISP_to_Video_Encoder/README.md#5-how-the-buffers-get-their-ddr-addresses).

#### Controls and the media controller

**V4L2 controls** change camera settings while it runs: exposure, gain, white balance, brightness, test pattern. They are set with `VIDIOC_S_CTRL` or `VIDIOC_S_EXT_CTRLS`, or from the command line:

```sh
v4l2-ctl -d /dev/video0 --set-ctrl=exposure=500
```

Controls are **optional**; without them the sensor runs on its driver's defaults.

The **media controller** (`/dev/mediaX`, the `media-ctl` tool) is different. It links the sensor, the CSI-2 receiver and the ISP into one pipeline and sets the format on each one. On SoC camera pipelines this setup is **required** before `/dev/videoX` will stream.

#### Is GStreamer required?

No. V4L2 is the kernel interface; GStreamer is one optional user-space framework built on top of it. A plain C program can call the same ioctls, and `v4l2-ctl --stream-mmap` is enough for a quick test. GStreamer's `v4l2src` element calls those same ioctls internally. Its value is chaining capture, conversion, encoding, display and network in one command:

```sh
gst-launch-1.0 v4l2src device=/dev/video0 \
  ! video/x-raw,width=1920,height=1080,format=NV12 ! kmssink
```

| Item | Layer | Needed? |
|---|---|---|
| V4L2 core and vendor drivers | Kernel | Yes |
| Media controller setup | Kernel API | Yes, for SoC camera pipelines |
| V4L2 controls | Kernel API | Optional |
| GStreamer or ffmpeg | User space | Optional, for convenience |

---

### 10. Summary table

| Idea | One line |
|---|---|
| J:a:b | Count Y and colour pairs on a 4 × 2 patch; bits per pixel = samples × bit depth ÷ 8 pixels |
| 4:4:4 / 4:2:2 / 4:2:0 / 4:0:0 | 24 / 16 / 12 / 8 bits per pixel at 8-bit |
| 10-bit | Same samples × 10; stored packed (3 per 32 bits) or padded (P010, 16 bits each) |
| Frame size | Active pixels only; blanking is for timing, not memory |
| Stride | Bytes per row including alignment padding; wrong stride → slanted picture |
| Planar vs semi-planar | Where Y and colour go (3 planes vs 2 planes) |
| Linear vs tiled | The order pixels are stored (rows vs 2D blocks) |
| HDR | Wider brightness and colour, 10/12-bit, PQ or HLG, metadata in InfoFrames |
| V4L2 | Kernel framework for video devices; vb2 buffers via MMAP, USERPTR or DMABUF |

#### Glossary

| Term | Meaning |
|---|---|
| Bit depth | Bits in each sample: 8, 10 or 12 |
| Chroma subsampling | Sharing one colour pair among several pixels |
| Stride / pitch | Bytes from the start of one row to the start of the next |
| Tile | A small 2D block of pixels stored contiguously |
| Detiling | Converting a tiled frame back to linear order |
| P010 | Semi-planar 4:2:0 with each 10-bit sample in a 16-bit word |
| I444 / YUV444P | Planar 4:4:4: three full-size planes |
| Nit | Unit of brightness (candela per square metre) |
| PQ / HLG | HDR transfer curves: perceptual quantizer / hybrid log-gamma |
| BT.709 / BT.2020 | Colour standards for SDR and for wide-gamut HDR |
| InfoFrame | Metadata sent in the HDMI blanking |
| V4L2 | Video4Linux2: the Linux video device framework |
| vb2 | videobuf2: the V4L2 buffer layer |
| CMA | Contiguous memory allocator: DDR reserved at boot for contiguous DMA buffers |
| dma-buf | A kernel handle that lets devices share one buffer without copying |
| Media controller | The Linux API that links and configures the blocks of a camera pipeline |

#### Further reading

- [YUV formats (Linux kernel documentation)](https://docs.kernel.org/userspace-api/media/v4l/pixfmt-yuv-planar.html)
- [Streaming I/O with memory mapping (Linux kernel documentation)](https://docs.kernel.org/userspace-api/media/v4l/mmap.html)
- [V4L2 user-space API (Linux kernel documentation)](https://docs.kernel.org/userspace-api/media/v4l/v4l2.html)
- [Media controller (Linux kernel documentation)](https://docs.kernel.org/userspace-api/media/mediactl/media-controller.html)

---

## Interview One-liner
*"For any YUV format I count samples on a 4 × 2 patch: 4:2:0 is 8 Y plus 2 Cb and 2 Cr, so 12 bits per pixel at 8-bit and 15 at 10-bit, which hardware stores packed or padded like P010. Frame size uses only active pixels, each row is padded to the hardware's stride, and encoders often use tiled order so a block is one DDR burst. HDR adds brightness range, 10-bit and metadata. On Linux, V4L2 exposes the camera as /dev/videoX: vb2 allocates MMAP or DMABUF buffers, the app loops QBUF and DQBUF, the media controller wires the pipeline, and GStreamer is just an optional layer on top."*
