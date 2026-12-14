ARG version
FROM almalinux:${version:-8}
# if we didn't give version details then it will take 8
ARG COURSE="docker" \
       TRAINER="siva" \
       DURATION="100hrs" \
       AUTHOR="joindevops"
RUN echo "Trainer is : ${TRAINER}"
CMD ["sleep", "300"]       
