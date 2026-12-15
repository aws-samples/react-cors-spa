![Continuous Integration](https://github.com/aws-samples/react-cors-spa/actions/workflows/ci.yml/badge.svg)

# Getting Started with the React Cors Application

## Architecture overview
![Architecture of the application once deployed to AWS](/architecture.png?raw=true)

The static assets of this Single Page Application (SPA) are deployed in an Amazon S3 bucket exposed through a dedicated Amazon CloudFront distribution. This distribution is configured (using a Custom Error Page) to redirect all HTTP 403 requests (unauthorized) to the main resource (index.html). This configuration allows the user to be redirected to the main page if he enters an invalid URL. For demo purposes, a Web Application Firewall hasn't been created/associated with this distribution but you should consider adding one for production deployment.

The REST API used by this application is deployed in an Amazon API Gateway (regional REST API) and exposed through a dedicated Amazon CloudFront distribution. For demo purposes, a Web Application Firewall hasn't been created/associated with this distribution but you should consider adding one for production deployment.


## Getting started

Prerequisites: [Node.js](https://nodejs.org/) 22 or 24 (the versions tested in CI) and npm.

In the project directory, run the following command to install all modules:
`npm install`

To start the application locally and access it on your browser (http://localhost:3000), run the following command:
`npm run dev`

## Deploying to AWS

In order to deploy to AWS, you have to take the following steps:
1. Deploy the CloudFormation Template from the project (`react-cors-spa-stack.yaml`) using AWS CLI or AWS Console
2. Once your stack is deployed, from the "Output" tab, identify the "APIDomain" value as well as the S3 bucket name ("BucketName")
3. Copy the CloudFront API domain identified at step 2 and insert it on line 13 of the src/pages/index.tsx file
4. Build the app (using `npm run build`) for distribution
5. Upload the content of the `out` folder into the S3 bucket identified at step 2 (Upload also the '_next' subdirectory). Upload `index.html` with a `Cache-Control: no-cache` header, so that CloudFront checks for a new version on every request instead of caching it for 24 hours. The other files have content hashes in their names and can stay cached:
   ```bash
   aws s3 sync out/ s3://<bucket-name>/ --exclude index.html
   aws s3 cp out/index.html s3://<bucket-name>/index.html --cache-control no-cache
   ```
   If you are updating an application deployed before this change, invalidate the cached `index.html` once: `aws cloudfront create-invalidation --distribution-id <spa-distribution-id> --paths /index.html /`
6. Access the application through the CloudFront distribution domain identified on the CloudFormation output value named "SPADomain"

## Available Scripts

In the project directory, you can run:

`npm run dev`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
`npm run build`

Builds the app as a static export to the `out` folder.\
The build is minified and the filenames include content hashes.\
See [Deploying to AWS](#deploying-to-aws) to publish it.

`npm run lint`

Runs ESLint on the project.

## License

This sample application is licensed under [the MIT-0 License](https://github.com/aws/mit-0).
