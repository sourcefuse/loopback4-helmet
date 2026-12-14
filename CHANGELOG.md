## Release [v10.0.0](https://github.com/sourcefuse/loopback4-helmet/compare/v9.0.1..v10.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/166) :- [refactor(chore)!: compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-helmet/commit/46bd0fdb9d22a557e9400af77a0e50077492b91c) was commited on November 27, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * chore(deps): compile with typescript 7 native compiler
      
      - - bump devDependencies: @loopback/build 13, eslint-config 17, testlab 9,
      
      -  typescript-eslint 8, @types/node 22
      
      - - install typescript 7.0.2 as @typescript/native for lb-tsc, and alias
      
      -  typescript to @typescript/typescript6 for the compiler API that eslint uses
      
      - - regenerate package-lock.json
      
      - - ignore src/release_notes JS in eslint; it sits outside the TS project
      
      - GH-166
      
      - * refactor(chore): add node 26 support and upgrade loopback packages
      
      - - engines &#34;22 || 24 || 26&#34;; CI matrix adds node 26
      
      - - bump @loopback/core 8, rest 16, boot 9, context 9
      
      - - override @loopback/core and @loopback/repository: boot 9, rest 16 and
      
      -  repository-json-schema 10 still declare peers on core ^7 / repository ^8
      
      - BREAKING CHANGE: Yes
      
      - GH-166
      
      - * fix(deps): resolve high and critical trivy vulnerabilities
      
      - - npm audit fix: proxy-addr 2.0.8, body-parser 2.4.0 / 1.20.9,
      
      -  brace-expansion 5.0.12, fast-uri 3.1.9, undici 6.29.1
      
      - BREAKING CHANGE: Yes
      
      - GH-166
      
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/164) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-helmet/commit/f7c1b0e9002c7f101e9c96a3e83d2f81af13afd0) was commited on August 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Clears the &#34;Node.js 20 is deprecated&#34; annotation emitted on every workflow run
      
      - by moving off action majors that still declare using: node20.
      
      - - bump actions/checkout from v4 to v5 in main.yaml, release.yaml,
      
      -  sync-docs.yaml (both checkout steps) and trivy.yaml
      
      - - bump actions/setup-node from v4 to v5 in main.yaml and release.yaml
      
      - - bump release.yaml node-version from &#39;22&#39; to &#39;24&#39;, within the
      
      -  &#34;22 || 24&#34; range declared in package.json engines
      
      - - drop the stale &#34;# UPDATED to v4&#34; comment on the setup-node step
      
      - - leave the main.yaml CI matrix [22, 24] unchanged; it already covers
      
      -  Node 24 and dropping 22 would reduce coverage
      
      - - leave the SHA-pinned aquasecurity/trivy-action step unchanged
      
      - GH-164
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-helmet/compare/v9.0.0..v9.0.1) August 11, 2026
Welcome to the August 11, 2026 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/162) :- [chore(deps): upgrade undici fixing five security advisories ](https://github.com/sourcefuse/loopback4-helmet/commit/37b28fc28d8e08d41d84fbcefcd16b633eda6263) was commited on August 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - upgrade undici fixing five security advisories
      
      - GH-162
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.0](https://github.com/sourcefuse/loopback4-helmet/compare/v8.1.0..v9.0.0) June 16, 2026
Welcome to the June 16, 2026 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/160) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-helmet/commit/3c1ea9abde8836ff76e35e9f3a0d1377ef7d7f65) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-160
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.0](https://github.com/sourcefuse/loopback4-helmet/compare/v8.0.0..v8.1.0) April 20, 2026
Welcome to the April 20, 2026 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [chore(deps): resolving package release issues ](https://github.com/sourcefuse/loopback4-helmet/commit/fbd6cdf89b16a9930d0e7d5e494a3b1fc11f8664) was commited on April 20, 2026 by [Vinay Gupta](mailto:vinay.gupta@sourcefuse.com)
    
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [chore(deps): upgrade dependencies and resolve compatibility issues ](https://github.com/sourcefuse/loopback4-helmet/commit/6c07a5d11c894a8c01c23ed803da82492b2b6ce2) was commited on April 20, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - * chore(deps): upgrade dependencies and resolve compatibility issues
      
      - * chore(deps): upgraded to latest dependencies, comment resolved
      
      - * chore(ci-cd): Modify npm ci command to ignore scripts
      
      - * chore(ci-cd): Change npm install to npm ci in release workflow
      
      - ---------
      
      - Co-authored-by: Vinay Gupta &lt;vinay.gupta@sourcefuse.com&gt; Co-authored-by:
      
      - yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [refactor(chore): fix audit vulnerability ](https://github.com/sourcefuse/loopback4-helmet/commit/9deb8a68a3ed6ec8d4c5074bf348b217145e2550) was commited on December 16, 2025 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Co-authored-by: Piyush Singh Gaur &lt;piyush.singh@Piyush-SFIN1664.local&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [feat(ci-cd): add trivy scan ](https://github.com/sourcefuse/loopback4-helmet/commit/270207b68f24c6e2626f9e5d6ccbbd1a221f41c5) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - * feat(ci-cd): add trivy scan
      
      - add trivy scan instead of synk
      
      - GH-150
      
      - * chore(docs): update readme
      
      - Corrected phrasing in the feedback section.
      
      - ---------
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt; 
      
      - Co-authored-by: yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/152) :- [chore(ci-cd): trusted publishing using oidc ](https://github.com/sourcefuse/loopback4-helmet/commit/79857ec428003065d4fe21bf3617e7850cc3ec97) was commited on October 27, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - update package json and workflow
      
      - GH-152
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.0](https://github.com/sourcefuse/loopback4-helmet/compare/v7.0.3..v8.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-helmet/commit/6445a17b435ec2c4a1516b9fd60b9828042e2e9b) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-148
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.3](https://github.com/sourcefuse/loopback4-helmet/compare/v7.0.2..v7.0.3) December 13, 2024
Welcome to the December 13, 2024 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-helmet/commit/bf372e1d2aad4a7d31aa85d5a7d7bca4d9f336f3) was commited on December 13, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - version update
      
      -  gh-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.2](https://github.com/sourcefuse/loopback4-helmet/compare/v7.0.1..v7.0.2) June 4, 2024
Welcome to the June 4, 2024 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-helmet/issues/120) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-helmet/commit/32c2ba0ff767bf42519265e681e566457395b1d7) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-120
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.1](https://github.com/sourcefuse/loopback4-helmet/compare/v7.0.0..v7.0.1) May 15, 2024
Welcome to the May 15, 2024 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [Changelog not generated](https://github.com/sourcefuse/loopback4-helmet/issues/118) :- [fix(ci-cd): add the step to generate changelog ](https://github.com/sourcefuse/loopback4-helmet/commit/284497291c7d2907d4162d5380096cff43200194) was commited on May 15, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - add the missing ci checks for pr
      
      -  GH-118
      
  
  - [Copy the Readme to root as well](https://github.com/sourcefuse/loopback4-helmet/issues/116) :- [docs(chore): copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-helmet/commit/a4f4883b0569f8c4f28170a3a5ec278a999ab018) was commited on May 13, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - copy the Readme to root as well
      
      -  GH-116
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.0.1](https://github.com/sourcefuse/loopback4-helmet/compare/v5.0.0..v5.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-helmet/issues/83) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-helmet/commit/44d9c9ece0c7d0c262fd3a4f740155d935810713) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-83
      
  
  - [Loopback version update](https://github.com/sourcefuse/loopback4-helmet/issues/74) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-helmet/commit/32de510779a7db3fc1962e4529f469d4fd3a765c) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-74
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.0.0](https://github.com/sourcefuse/loopback4-helmet/compare/v4.2.3..v5.0.0) June 7, 2023
Welcome to the June 7, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-helmet/issues/74) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-helmet/commit/b971cdd908d8167f2c8269ff9747bb82d8ed8b2d) was commited on May 19, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-74
      
  
  - [Remove support for node v14](https://github.com/sourcefuse/loopback4-helmet/issues/78) :- [feat(chore): remove support for node v14,v12,v10 ](https://github.com/sourcefuse/loopback4-helmet/commit/1fee84f271d5789346219573698fdf74bc5254aa) was commited on May 11, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - version 14, v12, v10, v8 of Nodejs reached its end of life
      
      -  BREAKING CHANGE:
      
      - End of life of node v14, node v12, node v10 and node v8
      
      -  GH-78
      
  
  - [License and Copyright Headers’ Year Upgradation](https://github.com/sourcefuse/loopback4-helmet/issues/76) :- [chore(maintenance): update license and copyright headers ](https://github.com/sourcefuse/loopback4-helmet/commit/d3b129bacc238f45e34258819de55e4b92fc96b6) was commited on May 4, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - to reflect the year change
      
      -  GH-76
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.3](https://github.com/sourcefuse/loopback4-helmet/compare/v4.2.2..v4.2.3) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-helmet/issues/74) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-helmet/commit/d3a05df9dde950bb974441d24294e4fe79280766) was commited on April 24, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-74
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.2](https://github.com/sourcefuse/loopback4-helmet/compare/v4.2.1..v4.2.2) March 10, 2023
Welcome to the March 10, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version update](https://github.com/sourcefuse/loopback4-helmet/issues/72) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-helmet/commit/c5fe04eeb0490f16a0e30f94de1bd64d3b2a14dd) was commited on March 10, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-72
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-helmet/issues/70) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-helmet/commit/f37999430b81bb020121bd172bff005d40adfdda) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-70
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.1](https://github.com/sourcefuse/loopback4-helmet/compare/v4.2.0..v4.2.1) February 20, 2023
Welcome to the February 20, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correct the changelog Format](https://github.com/sourcefuse/loopback4-helmet/issues/68) :- [fix(chore): correct the changelog format ](https://github.com/sourcefuse/loopback4-helmet/commit/d71c98af22b484487d24e254d4428e70b5b0f12e) was commited on February 20, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * fix(chore): correct the changelog format
      
      -  now issue description will be visible
      
      -  GH-68
      
      - * chore(deps): upgrading the packages version
      
      -  upgraded helmet and cookiejar
      
      -  GH-68
      
  
  - [Package Update : loopback4-helmet](https://github.com/sourcefuse/loopback4-helmet/issues/66) :- [fix(chore): remove all current vulnerability of loopback4-helmet ](https://github.com/sourcefuse/loopback4-helmet/commit/17d4b8deb030b574838a1b30e14dacdc401d85c0) was commited on February 20, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vulnerability of loopback4-helmet
      
      -  GH-66
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.0](https://github.com/sourcefuse/loopback4-helmet/compare/v4.1.4..v4.2.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-helmet. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-helmet/issues/-60) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-helmet/commit/7ad442fc49325ba36bcead5786fb1eaf9f657925) was commited on January 10, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * feat(chore): generate detailed and informative changelog
      
      -  Using Customizable npm package to generate changelog
      
      -  GH-60
      
      - * feat(chore): generate detailed and informative changelog
      
      -  Using Customizable npm package to generate changelog
      
      -  GH-60
      
  
  - [](https://github.com/sourcefuse/loopback4-helmet/issues/-58) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-helmet/commit/d03ce70d7119971e9b1ab8ade0f9610ef544e638) was commited on January 10, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest.
      
      -  GH-58
      
  
Clink on the above links to understand the changes in detail.
  ___

## [4.1.4](https://github.com/sourcefuse/loopback4-helmet/compare/v4.1.3...v4.1.4) (2022-12-05)

## [4.1.3](https://github.com/sourcefuse/loopback4-helmet/compare/v4.1.2...v4.1.3) (2022-10-31)

## [4.1.2](https://github.com/sourcefuse/loopback4-helmet/compare/v4.1.1...v4.1.2) (2022-09-09)

## [4.1.1](https://github.com/sourcefuse/loopback4-helmet/compare/v4.1.0...v4.1.1) (2022-06-17)

# [4.1.0](https://github.com/sourcefuse/loopback4-helmet/compare/v4.0.2...v4.1.0) (2022-05-26)

### Bug Fixes

- **deps:** remove vulnerabilities ([#37](https://github.com/sourcefuse/loopback4-helmet/issues/37)) ([747aae1](https://github.com/sourcefuse/loopback4-helmet/commit/747aae120e03bd26e373542fb69009bebb049583)), closes [#36](https://github.com/sourcefuse/loopback4-helmet/issues/36) [#36](https://github.com/sourcefuse/loopback4-helmet/issues/36)

### Features

- **ci-cd:** semantic-release ([#23](https://github.com/sourcefuse/loopback4-helmet/issues/23)) ([2a291bd](https://github.com/sourcefuse/loopback4-helmet/commit/2a291bdbc6e2cfec5e92ba04a262cf0b3580824e)), closes [#22](https://github.com/sourcefuse/loopback4-helmet/issues/22) [#22](https://github.com/sourcefuse/loopback4-helmet/issues/22)