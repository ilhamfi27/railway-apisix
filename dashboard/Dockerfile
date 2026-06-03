FROM apache/apisix-dashboard:3.0.1-centos

# Copy dashboard configuration
COPY conf.yaml /usr/local/apisix-dashboard/conf/conf.yaml

EXPOSE 9000

CMD ["./manager-api", "-c", "/usr/local/apisix-dashboard/conf/conf.yaml"]
