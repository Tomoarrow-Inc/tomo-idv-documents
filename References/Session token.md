Session token은 인증을 완료한 User의 앱으로만 전달되는 Token이며, 1시간의 수명을 가집니다. Client Service 에서는 이 Token을 검증하여 해당 Token을 가진 User가 IDV 인증을 통과한 User인지 판단 할 수 있습니다. 


```typescript
export async function validateToken(
  token: string, 
  additionalKey?: string
): Promise<TokenValidationResult> {
  try {
    console.log('========================================');
    console.log('🔍 토큰 검증 시작...');
    console.log('🔑 토큰:', token.substring(0, 50) + '...');
    console.log('🗝️  서버 Public Key:', additionalKey ? '제공됨' : 'No key provided');
    console.log('👤 예상 사용자 ID:', USER_ID);
    console.log('========================================');

    // 서버에서 받은 Base64로 인코딩된 Public Key 디코딩
    if (!additionalKey) {
      console.log('❌ 서버에서 Public Key가 제공되지 않음');
      return {
        isValid: false,
        error: '서버에서 Public Key가 제공되지 않았습니다.',
      };
    }

    console.log('🔓 서버에서 받은 Public Key 디코딩 시도...');
    const publicKey = decodePublicKey(additionalKey);
    if (!publicKey) {
      console.log('❌ 서버 Public Key 디코딩 실패');
      return {
        isValid: false,
        error: '서버 Public Key 디코딩에 실패했습니다.',
      };
    }
    console.log('✅ 서버 Public Key 디코딩 성공, 검증 진행');

    // 1. 토큰 형식 검증
    console.log('📋 Step 1: 토큰 형식 검증');
    const parts = token.split('.');
    console.log('   - 토큰 부분 개수:', parts.length);
    if (parts.length !== 3) {
      console.log('   ❌ 실패: JWT는 3개 부분으로 구성되어야 함');
      return {
        isValid: false,
        error: ERROR_MESSAGES.INVALID_FORMAT
      };
    }
    console.log('   ✅ 성공: 토큰 형식 올바름');

    const [headerEncoded, payloadEncoded, signature] = parts;
    console.log('   - Header:', headerEncoded.substring(0, 20) + '...');
    console.log('   - Payload:', payloadEncoded.substring(0, 20) + '...');
    console.log('   - Signature:', signature.substring(0, 20) + '...');

    // 2. 페이로드 디코딩 (서명 검증 전에 먼저 디코딩)
    console.log('📋 Step 2: 토큰 디코딩');
    let decodedToken: any;
    try {
      decodedToken = jwtDecode(token);
      console.log('   ✅ 디코딩 성공');
      console.log('   - sub (사용자 ID):', decodedToken.sub);
      console.log('   - iss (발급자):', decodedToken.iss);
      console.log('   - aud (대상자):', decodedToken.aud);
      console.log('   - iat (발급시간):', decodedToken.iat ? new Date(decodedToken.iat * 1000).toLocaleString() : '없음');
      console.log('   - exp (만료시간):', decodedToken.exp ? new Date(decodedToken.exp * 1000).toLocaleString() : '없음');
      console.log('   - jti (JWT ID):', decodedToken.jti);
      console.log('   - 전체 페이로드:', JSON.stringify(decodedToken, null, 2));
    } catch (decodeError) {
      console.log('   ❌ 디코딩 실패:', decodeError);
      return {
        isValid: false,
        error: ERROR_MESSAGES.DECODE_FAILED
      };
    }

    // 3. 만료시간 검증 (서명 검증 전에 먼저 확인)
    console.log('📋 Step 3: 만료시간 검증');
    const currentTime = Math.floor(Date.now() / 1000);
    
    // 만료시간이 매우 큰 숫자인 경우 처리 (과학적 표기법)
    let expTime = decodedToken.exp;
    if (typeof expTime === 'number' && expTime > 1e15) {
      console.log('   - 만료시간이 매우 큰 숫자로 감지됨, 정규화 시도');
      // 과학적 표기법을 일반 숫자로 변환
      expTime = Math.floor(expTime);
    }
    
    const expiresAt = expTime ? new Date(expTime * 1000) : null;
    const issuedAt = decodedToken.iat ? new Date(decodedToken.iat * 1000) : null;
    
    console.log('   - 현재 시간:', new Date(currentTime * 1000).toLocaleString());
    console.log('   - 토큰 만료시간 (원본):', decodedToken.exp);
    console.log('   - 토큰 만료시간 (변환):', expiresAt?.toLocaleString() || '없음');
    console.log('   - 토큰 발급시간:', issuedAt?.toLocaleString() || '없음');

    if (VALIDATION_RULES.validateExpiration && expTime && expTime < currentTime) {
      console.log('   ❌ 실패: 토큰이 만료됨');
      return {
        isValid: false,
        error: `${ERROR_MESSAGES.EXPIRED} 만료시간: ${expiresAt?.toLocaleString()}`,
        decodedToken,
        expiresAt: expiresAt || undefined,
        issuedAt: issuedAt || undefined
      };
    }
    console.log('   ✅ 성공: 토큰이 유효한 시간 범위 내');

    // 4. 서명 검증 (가장 중요한 단계)
    console.log('📋 Step 4: 서명 검증');
    if (VALIDATION_RULES.validateSignature) {
      try {
        console.log('   - Public Key 상태:', publicKey ? '제공됨' : 'undefined');
        console.log('   - ES256 서명 검증 시도 중...');
        const isSignatureValid = await verifyES256Signature(headerEncoded, payloadEncoded, signature, publicKey);
        
        if (!isSignatureValid) {
          console.log('   ❌ 실패: 서명이 유효하지 않음 (위조된 토큰일 수 있음)');
          return {
            isValid: false,
            error: `${ERROR_MESSAGES.INVALID_SIGNATURE} (위조된 토큰일 수 있음)`,
            decodedToken,
            expiresAt: expiresAt || undefined,
            issuedAt: issuedAt || undefined
          };
        }
        
        console.log('   ✅ 성공: ES256 서명 검증 통과');
      } catch (signatureError) {
        console.log('   ⚠️  ES256 서명 검증 중 오류 발생:', signatureError);
        console.log('   - 서명 검증 실패로 토큰 무효 처리');
        return {
          isValid: false,
          error: `${ERROR_MESSAGES.INVALID_SIGNATURE} (검증 오류: ${signatureError})`,
          decodedToken,
          expiresAt: expiresAt || undefined,
          issuedAt: issuedAt || undefined
        };
      }
    } else {
      console.log('   - 서명 검증 비활성화됨');
    }

    // 5. 사용자 ID 검증 (서버 토큰의 sub 필드와 하드코딩된 사용자 ID 비교)
    console.log('📋 Step 5: 사용자 ID 검증');
    if (VALIDATION_RULES.validateUserId) {
      const tokenUserId = decodedToken.sub; // 서버에서는 sub 필드에 사용자 ID 저장
      console.log('   - 토큰의 사용자 ID (sub):', tokenUserId);
      console.log('   - 예상 사용자 ID:', USER_ID);
      
      if (tokenUserId !== USER_ID) {
        console.log('   ❌ 실패: 사용자 ID가 일치하지 않음');
        return {
          isValid: false,
          error: `${ERROR_MESSAGES.INVALID_USER_ID} 예상: ${USER_ID}, 실제: ${tokenUserId}`,
          decodedToken,
          expiresAt: expiresAt || undefined,
          issuedAt: issuedAt || undefined
        };
      }
      console.log('   ✅ 성공: 사용자 ID 일치');
    } else {
      console.log('   - 사용자 ID 검증 비활성화됨');
    }

    // 6. 최종 결과 반환
    console.log('📋 Step 6: 최종 결과 생성');
    const result: TokenValidationResult = {
      isValid: true,
      decodedToken,
      expiresAt: expiresAt || undefined,
      issuedAt: issuedAt || undefined,
      userId: decodedToken.sub, // 서버 토큰에서는 sub 필드가 사용자 ID
      userRole: undefined, // 서버 토큰에는 역할 정보 없음
    };

    console.log('🎉 모든 검증 통과! 토큰이 유효합니다.');
    console.log('   - 사용자 ID:', result.userId);
    console.log('   - 만료시간:', result.expiresAt?.toLocaleString());
    console.log('   - 발급시간:', result.issuedAt?.toLocaleString());
    return result;

  } catch (error: any) {
    console.log('========================================');
    console.error('❌ 토큰 검증 실패:', error.message);
    console.error('❌ 에러 스택:', error.stack);
    console.log('========================================');
    
    return {
      isValid: false,
      error: error.message,
    };
  }
}
```