# Encode an indexed mesh in C++

Each row of `positions` holds one point's XYZ coordinates. Each triangle
contains three zero-based indices into that array. The two triangles below
share points 0 and 2.

Pass `true` for the identity mapping in `AddAttribute` so point *i* uses
position value *i*. With an explicit mapping (`false`), you must also call
`SetPointMapEntry` for each point. Writing attribute values alone does not
set that mapping.

The build commands below extract this program from the example.

```cpp
#include <iostream>
#include <iterator>

#include "draco/compression/decode.h"
#include "draco/compression/encode.h"

int main() {
  constexpr float positions[][3] = {
      {0, 0, 0}, {1, 0, 0}, {1, 1, 0}, {0, 1, 0}};
  constexpr int triangles[][3] = {{0, 1, 2}, {0, 2, 3}};

  draco::Mesh mesh;
  mesh.set_num_points(std::size(positions));
  draco::GeometryAttribute position;
  position.Init(draco::GeometryAttribute::POSITION, nullptr, 3,
                draco::DT_FLOAT32, false, sizeof(positions[0]), 0);
  const int id = mesh.AddAttribute(position, /*identity_mapping=*/true,
                                   mesh.num_points());
  if (id < 0) {
    std::cerr << "Could not add positions\n";
    return 1;
  }
  for (draco::PointIndex::ValueType i = 0; i < mesh.num_points(); ++i) {
    mesh.attribute(id)->SetAttributeValue(draco::AttributeValueIndex(i),
                                          positions[i]);
  }
  for (const auto &triangle : triangles) {
    mesh.AddFace({draco::PointIndex(triangle[0]), draco::PointIndex(triangle[1]),
                  draco::PointIndex(triangle[2])});
  }

  draco::Encoder encoder;
  draco::EncoderBuffer encoded;
  const auto status = encoder.EncodeMeshToBuffer(mesh, &encoded);
  if (!status.ok()) {
    std::cerr << status.error_msg() << '\n';
    return 1;
  }

  draco::DecoderBuffer input;
  input.Init(encoded.data(), encoded.size());
  draco::Decoder decoder;
  auto result = decoder.DecodeMeshFromBuffer(&input);
  if (!result.ok()) {
    std::cerr << result.status().error_msg() << '\n';
    return 1;
  }
  const auto &decoded = *result.value();
  std::cout << decoded.num_points() << " points, " << decoded.num_faces()
            << " faces\n";
  if (decoded.num_points() != std::size(positions) ||
      decoded.num_faces() != std::size(triangles)) {
    return 1;
  }
  return 0;
}
```

## Build and run

From the repository root on Linux with CMake, Make and a C++17 compiler:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --target draco_static --parallel 4
sed -n '/^```cpp$/,/^```$/p' docs/encode_mesh.md | sed '1d;$d' > build/encode_mesh.cc
c++ -std=c++17 -Isrc -Ibuild build/encode_mesh.cc build/libdraco.a -o build/encode_mesh
./build/encode_mesh
```

Expected output: `4 points, 2 faces`. Draco may reorder points and faces
during compression.
