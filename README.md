# Deploying LLaMA 8B on AMD BC-250 GPU

> **A Complete Guide Based on Real-World Testing and Problem-Solving**

## Hardware Overview

The AMD BC-250 is a specialized APU originally from PlayStation 5 devkits:

| Spec | Details |
|------|---------|
| **GPU** | 24 CU RDNA2 (Cyan Skillfish / GFX1013) |
| **VRAM** | 9-12 GB GDDR6 |
| **TDP** | 220W |
| **Architecture** | RDNA2 (similar to PS5, cut-down) |

---

## Recommended OS: Fedora 40+

> [!IMPORTANT]
> **Ubuntu has significant driver issues with BC-250.** Fedora provides the best driver support and community resources.

### Initial Installation

1. Install Fedora 40+ with **KDE Plasma** (GNOME has compatibility issues)
2. Boot with basic graphics mode if needed
3. Add boot parameter: `amdgpu.sg_display=0`

```bash
# Edit GRUB
sudo nano /etc/default/grub
# Add to GRUB_CMDLINE_LINUX_DEFAULT: amdgpu.sg_display=0
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## Driver Setup (Fedora)

### Community Setup Script (Recommended)

```bash
curl -s https://raw.githubusercontent.com/mothenjoyer69/bc250-documentation/refs/heads/main/fedora-setup.sh | sh
```

### Verify GPU Detection

```bash
# Check Vulkan (should show ~9 GB VRAM)
vulkaninfo --summary

# Expected output:
# deviceName = AMD Radeon Graphics (RADV GFX1013)
# Device-Local Memory: 9.18 GB
```

---

## LLM Setup with Ollama-Vulkan

> [!CAUTION]
> Standard Ollama uses ROCm which DOESN'T work properly with BC-250. You MUST use ollama-vulkan.

### Step 1: Install Build Dependencies

```bash
sudo dnf install -y cmake make gcc-c++ git wget golang \
  libcap-devel vulkan-loader-devel vulkan-headers \
  glslc glslang libshaderc-devel spirv-tools spirv-tools-devel
```

### Step 2: Clone and Build ollama-vulkan

```bash
# Clone the Vulkan fork
git clone -b vulkan https://github.com/whyvl/ollama-vulkan.git
cd ollama-vulkan

# Sync dependencies
make -f Makefile.sync clean sync

# Build (Default preset includes Vulkan)
cmake --preset Default
cmake --build build --parallel
cmake --install build --strip

# Build Go binary
source scripts/env.sh || true
mkdir -p dist/bin
go build -trimpath -buildmode=pie -o dist/bin/ollama .
```

### Step 3: Fix Known Build Issue

If you see `undefined: depPaths` error:

```bash
# Fix the missing variable
sed -i 's/gpuInfo.DependencyPath = depPaths/gpuInfo.DependencyPath = []string{filepath.Join(LibOllamaPath, "vulkan")}/' discover/gpu.go

# Rebuild
go build -trimpath -buildmode=pie -o dist/bin/ollama .
```

---

## Running ollama-vulkan

### Stop System Ollama First

```bash
sudo systemctl stop ollama
sudo systemctl disable ollama
sudo pkill -f ollama
```

### Start with Proper Permissions

```bash
# Set library path and run
export LD_LIBRARY_PATH="/home/$USER/ollama-vulkan/dist/lib/ollama/vulkan:/home/$USER/ollama-vulkan/dist/lib/ollama:$LD_LIBRARY_PATH"
sudo -E GGML_VULKAN=1 OLLAMA_HOST=0.0.0.0:11434 ./dist/bin/ollama serve &
```

### Test GPU Acceleration

```bash
# Pull small model first
./dist/bin/ollama pull tinyllama

# Run and verify GPU usage
./dist/bin/ollama run tinyllama "Hello GPU!"
```

**Success indicators in logs:**
- ✅ `loaded Vulkan backend from .../libggml-vulkan.so`
- ✅ `offloaded 23/23 layers to GPU`
- ✅ `Vulkan0 model buffer size = XXX MiB`

---

## Model Recommendations

### Models That Work (Under 4GB)

| Model | Size | Use Case |
|-------|------|----------|
| `llama3.2:3b` | 2.0 GB | General purpose |
| `phi3` | 2.3 GB | Fast, efficient |
| `codellama:7b` | 3.8 GB | Coding tasks |
| `mistral` | 4.1 GB | High quality |
| `llama3.1:8b` | 4.7 GB | Edge of limit |

```bash
./dist/bin/ollama pull llama3.2:3b
./dist/bin/ollama run llama3.2:3b "Write a Python script"
```

### Unlocking Larger Models (Memory Allocation Fix)

> [!IMPORTANT]
> By default, BC-250 reports a ~4GB max allocation size which blocks larger models. Apply this patch to fix it!

**Apply this patch to `ggml/src/ggml-vulkan/ggml-vulkan.cpp`:**

```diff
@@ -1912,6 +1912,7 @@ static vk_device ggml_vk_get_device(size_t idx) {
             device->max_memory_allocation_size = props3.maxMemoryAllocationSize;
         }

+        device->max_memory_allocation_size = 2147483646;
         device->vendor_id = device->properties.vendorID;
```

Or apply directly:
```bash
cd ollama-vulkan/ml/backend/ggml/ggml/src/ggml-vulkan/
sed -i '/device->max_memory_allocation_size = props3.maxMemoryAllocationSize;/a\        device->max_memory_allocation_size = 2147483646;' ggml-vulkan.cpp
```

Then rebuild:
```bash
cd ~/ollama-vulkan
rm -rf build
cmake --preset Default && cmake --build build --parallel && cmake --install build --strip
go build -trimpath -buildmode=pie -o dist/bin/ollama .
```

> Credit: [llama.cpp issue #5441](https://github.com/ggml-org/llama.cpp/issues/5441#issuecomment-1939476077)

### Models That Now Work (After Fix)

| Model | Size | Notes |
|-------|------|-------|
| `gemma2:9b` | 5.5 GB | ✅ Works with fix |
| `llama3.2-vision:11b` | 7.9 GB | ✅ Works with fix |
| `llama3.1:8b` | 4.9 GB | ✅ Works |

> [!NOTE]
> The fix overrides the reported max allocation to ~2GB chunks, allowing the driver to allocate in smaller blocks that fit within hardware limits.

---

## Custom GGUF Models

Load any GGUF from Hugging Face:

```bash
# Create Modelfile
cat > CustomModel << 'EOF'
FROM /path/to/your/model.gguf
SYSTEM "You are a helpful assistant."
PARAMETER temperature 0.7
EOF

# Create and run
./dist/bin/ollama create my-model -f CustomModel
./dist/bin/ollama run my-model
```

### Direct HuggingFace Models

```bash
./dist/bin/ollama run hf.co/bartowski/DeepSeek-Coder-V2-Lite-Instruct-GGUF
./dist/bin/ollama run hf.co/microsoft/phi-2-GGUF
```

---

## Troubleshooting

### "CAP_PERFMON not allowed"

```bash
# Option 1: Run as root
sudo -E ./dist/bin/ollama serve

# Option 2: Add capability
sudo setcap cap_perfmon+ep ./dist/bin/ollama
```

### GPU Not Detected

```bash
# Verify Vulkan libraries
ls -la dist/lib/ollama/vulkan/libggml-vulkan.so

# Check Vulkan driver
vulkaninfo | grep "deviceName"

# Force Vulkan debug
GGML_VULKAN_DEBUG=1 ./dist/bin/ollama serve
```

### "Address already in use"

```bash
sudo systemctl stop ollama
sudo pkill -f ollama
```

### Still Using CPU Instead of GPU

Ensure library path is set:
```bash
export LD_LIBRARY_PATH="$(pwd)/dist/lib/ollama/vulkan:$LD_LIBRARY_PATH"
```

---

## Multi-GPU Setup (Two BC-250s)

```bash
# Check device count
vulkaninfo | grep "Device Name"

# Enable both devices
export GGML_VK_VISIBLE_DEVICES=0,1
export OLLAMA_GPU_SPLIT="4GB,4GB"
GGML_VULKAN_DEBUG=1 ./dist/bin/ollama serve
```

---

## Quick Start Summary

```bash
# 1. Install Fedora 40+ with KDE

# 2. Run community driver setup
curl -s https://raw.githubusercontent.com/mothenjoyer69/bc250-documentation/refs/heads/main/fedora-setup.sh | sh

# 3. Install dependencies and build ollama-vulkan
sudo dnf install -y cmake make gcc-c++ git golang glslc glslang vulkan-loader-devel
git clone -b vulkan https://github.com/whyvl/ollama-vulkan.git && cd ollama-vulkan
cmake --preset Default && cmake --build build --parallel && cmake --install build --strip
go build -trimpath -buildmode=pie -o dist/bin/ollama .

# 4. Run with GPU
export LD_LIBRARY_PATH="$(pwd)/dist/lib/ollama/vulkan:$LD_LIBRARY_PATH"
sudo -E GGML_VULKAN=1 ./dist/bin/ollama serve &

# 5. Test
./dist/bin/ollama run llama3.2:3b "Hello from BC-250 GPU!"
```

---

## Resources

- [mothenjoyer69/bc250-documentation](https://github.com/mothenjoyer69/bc250-documentation) - Community driver documentation
- [whyvl/ollama-vulkan](https://github.com/whyvl/ollama-vulkan) - Ollama with Vulkan backend
- [9cb14c1ec0/ollama-vulkan](https://github.com/9cb14c1ec0/ollama-vulkan) - Alternative Vulkan fork
- [Hugging Face GGUF Models](https://huggingface.co/models?library=gguf) - 45,000+ compatible models
