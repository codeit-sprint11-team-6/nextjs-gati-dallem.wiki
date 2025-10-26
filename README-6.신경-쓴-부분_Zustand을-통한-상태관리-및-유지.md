
Cheorizzang edited this page on Jan 5, 2023 · [3 revisions](https://github.com/likelion-project-README/README/wiki/README-6.%EC%8B%A0%EA%B2%BD-%EC%93%B4-%EB%B6%80%EB%B6%84_Recoil%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%83%81%ED%83%9C%EA%B4%80%EB%A6%AC-%EB%B0%8F-%EC%9C%A0%EC%A7%80/_history)
Recoil을 통한 상태관리 및 유지
새로고침 시에도 로그인 상태를 유지하기 위해 Recoil-persist 라이브러리를 사용해 로컬 스토리지에 저장하고 받아오는 방식을 채택했습니다.

LoginData.js
import { atom } from 'recoil';
import { recoilPersist } from 'recoil-persist';
import logoProfile from '../assets/logo-profile.svg';

const { persistAtom } = recoilPersist();

export const accountnameData = atom({
  key: 'accountname',
  default: '',
  effects_UNSTABLE: [persistAtom],
});

export const profileImageData = atom({
  key: 'image',
  default: logoProfile,
  effects_UNSTABLE: [persistAtom],
});

이메일 로그인, 회원가입을 통한 로그인 시 유저의 계정 ID와 프로필 이미지가 atom에 저장됩니다.

EmailLogin.jsx
import { useSetRecoilState } from 'recoil';
import { accountnameData, profileImageData, isLogin } from '../../atoms/LoginData';

**const setAccountNameData = useSetRecoilState(accountnameData);
const setProfileImageData = useSetRecoilState(profileImageData);**
	
const handleSubmit = async (e) => {
	**const data = await emailLoginAPI(email, password);**
	localStorage.setItem('token', data.user.token);
	**setAccountNameData(data.user.accountname);
	setProfileImageData(data.user.image);**
	setIsLoginState(true);
	}
};

프로필 수정 페이지에서 계정 ID와 프로필 이미지를 수정할 경우 변경된 값을 다시 atom의 value로 설정해 해당 atom을 구독하고 있는 컴포넌트에서도 변경된 값을 반영하도록 했습니다.

ProfileEdit.jsx
import { accountnameData, profileImageData } from '../../atoms/LoginData';

**const setEditedProfileImg = useSetRecoilState(profileImageData);
const setEditedAccoutName = useSetRecoilState(accountnameData);**

const editProfile = async (e) => {
      const editedUserData = await editProfileAPI(
        userName,
        userId,
        userIntro,
        uerImg,
      );
      **setEditedProfileImg(editedUserData.image);
      setEditedAccoutName(editedUserData.accountname);**
    }
  };

Comment.jsx
import { useRecoilValue } from 'recoil';
import { profileImageData } from '../../atoms/LoginData';

const Comment = () => {
  **const loginedProfileImg = useRecoilValue(profileImageData);**
	(중략)
	return (
	    <S.CommentCont className='max-width min-width'>
	      <S.CommentForm onSubmit={handleSubmit}>
	        **<S.UserImg src={loginedProfileImg} alt='유저 프로필 이미지' />**
	        <S.CommentLab htmlFor='comment' />
	        <S.CommentInp
	          placeholder='댓글을 입력해 주세요.'
	          onChange={handleChange}
	          required
	          id='comment'
	          value={inpValue}
	          ref={inpRef}
	        />
	        <S.PostBtn isBtnActive={isBtnActive}>게시</S.PostBtn>
	      </S.CommentForm>
	    </S.CommentCont>
	  );
}