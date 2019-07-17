# Encryption Api
* convert text to encrypted text- POST: http://localhost:8080/api/v1/encryption
## Request body:
`{
	"originalText":"Chakri@123"
 }`

# Decryption Api
* convert encrypted text to original text- POST: http://localhost:8080/api/v1/decryption/{encryptedText}