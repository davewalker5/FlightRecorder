FROM mcr.microsoft.com/dotnet/aspnet:11.0
ENV ASPNETCORE_URLS=http://+:80
ARG VERSION
COPY flightrecorder.api-${VERSION}.0 /opt/flightrecorder.api
WORKDIR /opt/flightrecorder.api/bin
ENTRYPOINT [ "./FlightRecorder.Api" ]
