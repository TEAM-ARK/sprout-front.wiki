# Ant Design 설치하기

1. `npm i antd`로 ant design을 설치해줍니다. 
2. Typescript가 적용된 경우라면 _app.tsx 혹은 _app.jsx에 수동으로 antd 스타일시트를 import 해줍니다. 이 코드를 추가해줘야 Ant Design이 제대로 적용됩니다.   
   코드는 아래와 같습니다. 
   ```jsx
   import 'antd/dist/antd.css';
   ```
3. 만약 _app.tsx 파일이 생성되지 않은 경우라면 간단히 아래와 같은 소스코드를 작성해주면 됩니다.
   ```jsx
   import React, { FC } from 'react';
   import Head from 'next/head';
   import 'antd/dist/antd.css';
   import { AppProps } from 'next/app';

   const Sprout: FC<AppProps> = ({ Component, pageProps }: AppProps) => {
   return (
     <>
       <Head>
         <title>Sprout</title>
        </Head>
        <Component {...pageProps} />
     </>
    );
   };

   export default Sprout;
   ```