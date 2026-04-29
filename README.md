# Plant Disease Classification - Agentic Edition
Dự án phân loại sâu bệnh trên cây trồng, được hiện đại hóa theo mô hình Agentic của Docker.

## Tech Stack
- **AI Model:** MobileNetV2 (TensorFlow/Keras)
- **DevOps:** Docker, Docker Compose
- **Standard:** MCP (Model Context Protocol) for Agentic Integration

## DevOps Workflow
1. **Containerization:** Ứng dụng được đóng gói qua Dockerfile để đảm bảo tính nhất quán.
2. **Agentic Link:** Sử dụng Docker Compose để liên kết mô hình AI với Agentic Framework, cho phép AI tự động gọi tool phân loại bệnh.