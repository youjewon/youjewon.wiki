# 1. 기초 개념

* 이미지를 로드하고 표시 : cv::imread, cv::imshow
* 비디오 캡쳐 사용 : cv::VideoCapture
* 이미지 저장하기 : cv::imwrite
* 이미지의 기본 속성 (해상도, 채널 등)

```cpp
#include <opencv2/opencv.hpp>
int main()
{
	// 이미지 로드
	cv::Mat img = cv::imread("lena_std.tif");
	if (img.empty()) {
		std::cerr << "Could not read the image" << std::endl;
		return 1;
	}
	cv::imshow("DIsplay window", img);
	cv::waitKey(0); // 키 입력을 기다림
	return 0;
}
```

# 2. 이미지 처리 기초
### Grayscale 변환
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // Grayscale 이미지 변환
    cv::Mat gray_img;
    cv::cvtColor(img, gray_img, cv::COLOR_BGR2GRAY);

    // Grayscale 이미지 보여주기
    cv::imshow("Nomal Image", img);
    cv::imshow("Gray Image", gray_img);
    cv::waitKey(0);
    return 0;
}
```
![image](https://github.com/user-attachments/assets/1d21482e-40d4-4acf-afb8-e39664834863)

### 이미지 크기 조절
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // 이미지 크기 조절
    cv::Mat resized_img;
    cv::resize(img, resized_img, cv::Size(400, 300)); // 너비 400, 높이 300으로 조절

    // 크기 조절된 이미지 보여주기
    cv::imshow("Nomal image", img);
    cv::imshow("Resized Image", resized_img);
    cv::waitKey(0);
    return 0;
}

```
![image](https://github.com/user-attachments/assets/4ba2313e-a358-4ddb-a38d-6a828b7d08bf)




### 이미지 필터링 - 블러링
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // Gaussian 블러 적용
    cv::Mat blurred_img;
    cv::GaussianBlur(img, blurred_img, cv::Size(15, 15), 0);

    // 블러링된 이미지 보여주기
    cv::imshow("Nomal Image", img);
    cv::imshow("Blurred Image", blurred_img);
    cv::waitKey(0);
    return 0;
}
```
![image](https://github.com/user-attachments/assets/afcf9f1c-05a6-40d6-b23f-d3b97da0e2d9)

### 에지 검출 예제 Canny
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // Grayscale 변환
    cv::Mat gray_img;
    cv::cvtColor(img, gray_img, cv::COLOR_BGR2GRAY);

    // Canny 에지 검출
    cv::Mat edges;
    cv::Canny(gray_img, edges, 100, 200);

    // 에지 검출 결과 보여주기
    cv::imshow("Nomal Image", img);
    cv::imshow("Canny Edges", edges);
    cv::waitKey(0);
    return 0;
}
```
![image](https://github.com/user-attachments/assets/2a3ddfe7-706f-4a1c-9300-c82d32106865)

### 이미지 기하학적 변환 - 회전
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // 회전 중심 및 각도 설정
    cv::Point2f center(img.cols / 2.0f, img.rows / 2.0f);
    cv::Mat rotation_matrix = cv::getRotationMatrix2D(center, 45, 1.0); // 45도 회전

    // 회전된 이미지 생성
    cv::Mat rotated_img;
    cv::warpAffine(img, rotated_img, rotation_matrix, img.size());

    // 회전된 이미지 보여주기
    cv::imshow("Nomal Image", img);
    cv::imshow("Rotated Image", rotated_img);
    cv::waitKey(0);
    return 0;
}

```
![image](https://github.com/user-attachments/assets/69b4e5af-d0ba-46b2-9857-84c3fb23b8c6)


# 3. 고급 이미지 처리
### 이미지 간의 산술 연산 예제
```cpp
여기는 잠시 보류 color를 뽑아내서 각 color별 합차구하는 코드 작성해보기
```

### 윤곽선 검출 예제
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // Grayscale 변환
    cv::Mat gray_img;
    cv::cvtColor(img, gray_img, cv::COLOR_BGR2GRAY);

    // Canny 에지 검출
    cv::Mat edges;
    cv::Canny(gray_img, edges, 100, 200);

    // 윤곽선 검출
    std::vector<cv::Vec4i> hierarchy;
    std::vector<std::vector<cv::Point>> contours;
    cv::findContours(edges, contours, hierarchy, cv::RETR_TREE, cv::CHAIN_APPROX_SIMPLE);

    // 윤곽선 그리기
    cv::Mat contour_img = img.clone();
    cv::drawContours(contour_img, contours, -1, cv::Scalar(0, 255, 0), 2); // 초록색 윤곽선

    // 결과 보여주기
    cv::imshow("Contours", contour_img);
    cv::waitKey(0);
    return 0;
}
```
![image](https://github.com/user-attachments/assets/cca80933-44ff-45b1-999c-a2c1aee2ea61)

### 허프 변환을 이용한 직선 검출 예제
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // 이미지 로드
    cv::Mat img = cv::imread("lena_std.tif");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    // Grayscale 변환
    cv::Mat gray_img;
    cv::cvtColor(img, gray_img, cv::COLOR_BGR2GRAY);

    // Canny 에지 검출
    cv::Mat edges;
    cv::Canny(gray_img, edges, 100, 200);

    // 허프 변환을 이용한 직선 검출
    std::vector<cv::Vec2f> lines;
    cv::HoughLines(edges, lines, 1, CV_PI / 180, 150); // 1픽셀 해상도, 1도 각도 해상도

    // 직선을 이미지에 그리기
    cv::Mat hough_lines_img = img.clone();
    for (size_t i = 0; i < lines.size(); i++) {
        float rho = lines[i][0];
        float theta = lines[i][1];
        cv::Point pt1, pt2;
        double a = cos(theta);
        double b = sin(theta);
        double x0 = a * rho;
        double y0 = b * rho;
        pt1.x = cvRound(x0 + 1000 * (-b));
        pt1.y = cvRound(y0 + 1000 * (a));
        pt2.x = cvRound(x0 - 1000 * (-b));
        pt2.y = cvRound(y0 - 1000 * (a));
        cv::line(hough_lines_img, pt1, pt2, cv::Scalar(0, 0, 255), 2); // 빨간색 직선
    }

    // 결과 보여주기
    cv::imshow("Hough Lines", hough_lines_img);
    cv::waitKey(0);
    return 0;
}

```

![image](https://github.com/user-attachments/assets/0bff50e7-247a-4596-adc6-4e8bc2c3fa34)

# 4. 객체 검출 및 추적 예제

### Haar Cascade 얼굴 검출
```cpp
#include <opencv2/opencv.hpp>

int main() {
    // Haar Cascade 파일 로드
    cv::CascadeClassifier face_cascade;
    if (!face_cascade.load("haarcascade_frontalface_default.xml")) {
        std::cerr << "Error loading cascade file" << std::endl;
        return -1;
    }

    // 이미지 로드
    cv::Mat img = cv::imread("face.jpg");
    if (img.empty()) {
        std::cerr << "Could not read the image" << std::endl;
        return 1;
    }

    cv::Mat resized_img;
    cv::resize(img, resized_img, cv::Size(600, 600));

    // 얼굴 검출
    std::vector<cv::Rect> faces;
    face_cascade.detectMultiScale(resized_img, faces, 1.1, 4);

    // 얼굴 위치에 사각형 그리기
    for (size_t i = 0; i < faces.size(); i++) {
        cv::rectangle(resized_img, faces[i], cv::Scalar(255, 0, 0), 2); // 파란색 사각형
    }

    // 얼굴 검출 결과 보여주기
    cv::imshow("Detected Faces", resized_img);
    cv::waitKey(0);
    return 0;
}

```
![image](https://github.com/user-attachments/assets/86ff7632-2cbb-44c2-b72a-210d11a63555)


### 실시간 열굴 검출 예제

```cpp
#include <opencv2/opencv.hpp>

int main() {
    // Haar Cascade 파일 로드
    cv::CascadeClassifier face_cascade;
    if (!face_cascade.load("haarcascade_frontalface_default.xml")) {
        std::cerr << "Error loading cascade file" << std::endl;
        return -1;
    }

    // 웹캠 열기
    cv::VideoCapture cap(0); // 0은 기본 웹캠
    if (!cap.isOpened()) {
        std::cerr << "Error: Could not open camera" << std::endl;
        return -1;
    }

    cv::Mat frame;
    while (true) {
        cap >> frame; // 웹캠으로부터 프레임 읽기
        if (frame.empty()) break;

        // 얼굴 검출
        std::vector<cv::Rect> faces;
        face_cascade.detectMultiScale(frame, faces, 1.1, 4);

        // 얼굴 위치에 사각형 그리기
        for (size_t i = 0; i < faces.size(); i++) {
            cv::rectangle(frame, faces[i], cv::Scalar(255, 0, 0), 2); // 파란색 사각형
        }

        // 결과 보여주기
        cv::imshow("Live Face Detection", frame);

        if (cv::waitKey(30) >= 0) break; // ESC 키를 누르면 종료
    }

    return 0;
}

```

