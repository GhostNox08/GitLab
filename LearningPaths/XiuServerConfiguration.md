> [Learning](../README.md)>[Learning Paths](./README.md)> XIU Video Server


# XIU Video server configuration


## Prerequisites

- Debian installed
- Git installed
- [Rust development environment](../rust/RustOnDebian.md)


## Download and compile the XIU Server

Create a working directory if you don´t have one.

Go to the working directory and clone the XIU server project.

```bash
git clone https://github.com/harlanc/xiu.git 
```
Build release version

```bash
cargo build --release
```

You will find the binary executable file called xiu inside the target/release directory.

To run xiu listening to port 1935 using the rtmp protocol:

```bash
xiu -r1935
```

## Test the server

The easiest way to test the server is streaming a video to the server and connecting to the stream from the server.

### Stream a video to the server
In a linux box, install ffmpeg, download a video file and stream it to the video server.

```bash
sudo apt install ffmpeg
```

Download a sample video file
```bash
curl -O https://test-videos.co.uk/vids/bigbuckbunny/mp4/h265/360/Big_Buck_Bunny_360_10s_28MB.mp4
```

Stream the video file to the video server.
> Do not forget to set the video server ip!

```bash
ffmpeg -re -stream_loop -1 -i Big_Buck_Bunny_360_10s_28MB.mp4 -c:a copy -c:v copy -f flv -flvflags no_duration_filesize rtmp://<video server IP>:1935/live/test
```

To read the stream, run ffplay
```bash
ffplay -i rtmp://<video server ip>:1935/live/test
```



