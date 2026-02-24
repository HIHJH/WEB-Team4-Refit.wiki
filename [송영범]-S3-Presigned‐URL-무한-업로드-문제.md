## Presigned-URL 도입 배경
- Refit은 면접 단위로 **자기소개서 PDF 파일을 업로드**할 수 있는 기능을 제공합니다.
- PDF 파일을 업로드하고 다운로드하는 기능을 구현하기 위해 **AWS S3 Presigned-URL**을 사용하기로 결정하였습니다.
<br>

## Presigned-URL 동작 방식
### 파일 업로드
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/b93eb290-3073-4fb7-bd37-6f188f8f8288" />

**0. 인증 정보 부여**
- AWS가 발급한 인증 정보를 서버에 부여합니다.
- 이 한번 부여한 인증 정보는 재사용할 수 있습니다.

**1. 업로드 URL 요청**
- 클라이언트가 파일 업로드를 위한 URL을 요청합니다.

**2. 업로드 URL 생성**
- 서버는 인증 정보를 사용하여 업로드 URL을 생성합니다.
- 이 때 서버는 URL에 `Key` 값과 만료시간 등의 정보를 설정합니다.
  - **Key**: S3 버킷에 저장되는 경로+파일명. Presigned URL은 S3의 해당 파일에만 접근할 수 있는 권한을 부여합니다.
  - **만료 시간**: URL을 사용할 수 있는 기간. 만료된 URL을 사용하여 업로드할 수 없습니다. 만료 시간은 URL 유출에 의한 피해를 줄입니다.

**3. 업로드 URL 응답**
- 생성한 업로드 URL을 클라이언트에게 전달합니다.

**4. 파일 업로드**
- 클라이언트는 발급받은 URL을 사용하여 버킷에 파일을 업로드합니다.

<br>

- **Presigned-URL 방법은 파일이 서버를 거치지 않기 때문에 서버에 대한 부하가 적습니다.**
- **다운로드도 동일한 구조로 동작합니다.**

<br>

## 최초 구현
### 파일 업로드
<details>
<summary>그림</summary>
<div markdown="1">
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/948cfe14-2861-4242-8e0b-e77f65056278" />
</div>
</details>

### 파일 다운로드
<details>
<summary>그림</summary>
<div markdown="1">
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/f301ed3f-1da4-4b71-862a-fe9119cd23c2" />
</div>
</details>

### 파일 삭제
<details>
<summary>그림</summary>
<div markdown="1">
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/2c5c1f16-2124-47c8-9e2a-bc56d137df21" />
</div>
</details>

<br>

## 최초 구현 문제점: _S3 파일 무한 업로드_
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/44b0d294-743e-41c7-92cd-7121fe50f18b" />

- 서버는 업로드 URL을 발급한 이후 **클라이언트의 업로드 시점**을 제어할 수 없습니다.
- 업로드 URL이 만료되지 않았다면, URL 소유자는 **언제든 파일을 업로드** 할 수 있습니다.
- 위 특성으로 악성 사용자가 **S3에 계속해서 새로운 파일을 생성**할 수 있는 문제가 존재합니다.

<br>

## 해결 방법: 파일 key 값은 1회만 생성, 이후 변하지 않음
핵심 아이디어는 면접(Interview)당 PDF 저장 Key를 고정하는 것입니다.
- DB의 `resourceKey` 값이 `null`인 경우에만 **최초 1회 Key를 생성**
- 파일 삭제 시에도 DB의 key 값은 제거하지 않음
- key는 최초 생성 이후 절대 변경되지 않음

### 변경에 따른 추가 고려사항
이렇게 변경하면 DB의 key를 기준으로 파일의 존재 여부를 확인할 수 없다는 문제가 발생합니다.
- Presigned-URL 방식에서 서버가 실제 파일의 존재 여부를 정확하게 알 수 없습니다.
- 클라이언트가 업로드 성공 여부를 API 호출로 알리는 방식은 악성 공격자가 조작할 수 있습니다.
- 이런 문제를 근본적으로 해결하기 위해 파일의 존재 여부를 서버가 S3에 직접 확인하도록 하였습니다.

### 변경 코드

`InterviewService.java`
```java
@Transactional
public PdfFilePresignResponse createPdfUploadUrl(Long interviewId) {
    
    // 생략

    // 추가: DB에 저장된 Key 값이 null 인 경우에만 새로 Key를 생성
    if (resourceKey == null) {
        resourceKey = s3FolderNameProperty.interviewPdf() + UUID.randomUUID() + ".pdf";
        interview.updatePdfResourceKey(resourceKey);
    }

}
```

<details>
<summary>추가 문제점</summary>
<div>

- createPdfUploadUrl이 연속하여 호출될 경우 resourceKey에 대한 **Race Condition** 발생 가능
- <a href="">해결 방법</a>

</div>
</details>

```java
@Transactional
public void deletePdf(Long interviewId) {
    
    // 생략

    // 제거: key 값을 null로 설정
    //interview.updatePdfResourceKey(null);

}
```

`S3Util.java`
```java
@Component
@RequiredArgsConstructor
public class S3Util {

    // 생략

    // 파일의 존재 여부를 S3에 직접 확인
    public boolean existsByResourceKey(String resourceKey) {
        try {
            s3Client.headObject(HeadObjectRequest.builder()
                    .bucket(s3Property.bucket())
                    .key(resourceKey)
                    .build());
            return true;
        } catch (NoSuchKeyException e) {
            return false;
        } catch (S3Exception e) {
            if (e.statusCode() == 404) return false;
            throw e;
        }
    }
}

```

### 관련 PR
- https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/pull/387
- https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/pull/409
- https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/pull/418
- https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/pull/462
- https://github.com/softeerbootcamp-7th/WEB-Team4-Refit/pull/475

### 관련 아티클
<a href="">Presigned-PUT vs Presigned-POST</a>